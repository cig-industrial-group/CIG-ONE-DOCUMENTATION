# 📝 TAREA-005: Sistema de Bootstrap Remoto con Firma Criptográfica

## 🎯 CONTEXTO DEL PROYECTO

**Nombre**: CIG ONE  
**Visión**: Ecosistema empresarial modular para manufactura industrial con arquitectura Core + Módulos Descargables  
**Modelo**: Licenciamiento por módulos (perpetuo/suscripción) con validación online + grace period 72h  
**Arquitectura**: Core (cascarón base) + Módulos independientes descargables desde GitHub Releases  
**Stack Tecnológico**:
- Framework: Next.js 16 (App Router)
- UI: React 19
- Lenguaje: TypeScript (modo estricto)
- ORM: Prisma (latest)
- Base de Datos: PostgreSQL 16+
- Runtime: Bun (latest)

## 🛡️ PRINCIPIOS FUNDAMENTALES

1. **Fail-Fast**: Si el bootstrap falla o la firma es inválida, el sistema NO opera
2. **Defensa en Profundidad**: Validación criptográfica antes de confiar en cualquier configuración
3. **Integridad de Software**: Solo configuraciones firmadas por el servidor central son aceptadas
4. **No Hardcodear**: URLs de configuración nunca están en código, siempre vienen del bootstrap

## 🚫 PROHIBICIONES ABSOLUTAS

- Hardcodear URLs de configuración en código o variables de entorno
- Confiar en respuestas del bootstrap sin validar firma criptográfica
- Continuar la ejecución del sistema si el bootstrap falla
- Cachear configuraciones del bootstrap por más de 1 hora
- Usar HTTP (solo HTTPS con certificado válido)

## 🎯 MISIÓN

Implementar el sistema de bootstrap remoto que obtiene URLs de configuración (licencia, módulos, auditoría) desde un servidor central, validando la integridad de la respuesta mediante firma criptográfica ECDSA P-256. Si la validación falla, el sistema se niega a iniciar.

## 📁 ARCHIVOS ESPERADOS

```
/src/core/bootstrap
├── services/
│   ├── bootstrap.service.ts
│   └── signature-verifier.service.ts
├── types/
│   └── bootstrap.types.ts
└── utils/
    └── public-key.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA

### bootstrap.types.ts

```typescript
export interface BootstrapConfig {
  licenseValidationUrl: string;
  moduleRegistryUrl: string;
  auditServiceUrl: string;
  publicKeyFingerprint: string;
  expiresAt: string; // ISO 8601
}

export interface SignedBootstrapPayload {
  config: BootstrapConfig;
  signature: string; // ECDSA P-256 en base64
  timestamp: string; // ISO 8601
}
```

### public-key.ts

```typescript
// Clave pública del servidor de bootstrap (hardcodeada en el binario)
// Esta es la ÚNICA excepción a la regla de "no hardcodear"
// porque es la raíz de confianza del sistema
export const BOOTSTRAP_PUBLIC_KEY = `
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE...
-----END PUBLIC KEY-----
`.trim();
```

### signature-verifier.service.ts

```typescript
import { createVerify } from 'crypto';
import { BOOTSTRAP_PUBLIC_KEY } from '../utils/public-key';

export class SignatureVerifierService {
  async verify(payload: string, signature: string): Promise<boolean> {
    const verifier = createVerify('SHA256');
    verifier.update(payload);
    verifier.end();

    const signatureBuffer = Buffer.from(signature, 'base64');
    return verifier.verify(BOOTSTRAP_PUBLIC_KEY, signatureBuffer);
  }
}
```

### bootstrap.service.ts

```typescript
import { BootstrapConfig, SignedBootstrapPayload } from '../types/bootstrap.types';
import { SignatureVerifierService } from './signature-verifier.service';
import { prisma } from '@/lib/prisma';
import { registrarEventoAuditoria } from '@/core/audit/services/audit-logger.service';

const BOOTSTRAP_URL = process.env.BOOTSTRAP_REMOTE_URL!;
const CACHE_TTL = 60 * 60 * 1000; // 1 hora

export class BootstrapService {
  private signatureVerifier = new SignatureVerifierService();
  private cachedConfig: BootstrapConfig | null = null;
  private cacheTimestamp = 0;

  async getConfig(): Promise<BootstrapConfig> {
    // 1. Verificar caché
    if (this.cachedConfig && Date.now() - this.cacheTimestamp < CACHE_TTL) {
      return this.cachedConfig;
    }

    // 2. Obtener configuración del servidor remoto
    const response = await fetch(BOOTSTRAP_URL, {
      method: 'GET',
      headers: { 'Accept': 'application/json' },
    });

    if (!response.ok) {
      await this.logFailure('BOOTSTRAP_FETCH_FAILED', { status: response.status });
      throw new Error('Bootstrap remoto no disponible');
    }

    const signedPayload: SignedBootstrapPayload = await response.json();

    // 3. Validar firma criptográfica
    const payloadString = JSON.stringify(signedPayload.config);
    const isValidSignature = await this.signatureVerifier.verify(
      payloadString,
      signedPayload.signature
    );

    if (!isValidSignature) {
      await this.logFailure('BOOTSTRAP_SIGNATURE_INVALID', {
        timestamp: signedPayload.timestamp,
      });
      throw new Error('Firma de bootstrap inválida');
    }

    // 4. Validar expiración
    const expiresAt = new Date(signedPayload.config.expiresAt);
    if (expiresAt < new Date()) {
      await this.logFailure('BOOTSTRAP_CONFIG_EXPIRED', {
        expiresAt: signedPayload.config.expiresAt,
      });
      throw new Error('Configuración de bootstrap expirada');
    }

    // 5. Cachear configuración válida
    this.cachedConfig = signedPayload.config;
    this.cacheTimestamp = Date.now();

    // 6. Guardar en BD para persistencia
    await prisma.systemConfig.upsert({
      where: { key: 'bootstrap_config' },
      update: { value: JSON.stringify(signedPayload.config) },
      create: {
        key: 'bootstrap_config',
        value: JSON.stringify(signedPayload.config),
      },
    });

    return signedPayload.config;
  }

  private async logFailure(action: string, metadata: any) {
    await registrarEventoAuditoria({
      userId: null,
      action,
      resource: 'bootstrap',
      metadata,
      ipAddress: 'system',
    });
  }
}
```

## ✅ CRITERIOS DE ACEPTACIÓN

1. ✅ Consumo del endpoint de bootstrap remoto vía HTTPS
2. ✅ Validación de firma criptográfica ECDSA P-256 antes de confiar en la configuración
3. ✅ Comportamiento Fail-Fast: Si la firma es inválida o el servicio no responde, se lanza excepción
4. ✅ Validación de expiración de la configuración (campo `expiresAt`)
5. ✅ Caché en memoria con TTL de 1 hora (no más)
6. ✅ Persistencia en BD (`SystemConfig`) para recuperación tras reinicio
7. ✅ Cada fallo de bootstrap se registra en `AuditLog` con acción específica
8. ✅ La clave pública está hardcodeada en el binario (raíz de confianza)
9. ✅ Servicio inyectable y testeable (dependencia de `SignatureVerifierService`)
10. ✅ TypeScript estricto: todos los tipos definidos y validados

## 📚 REFERENCIAS NORMATIVAS

- **ADR-003**: Bootstrap Remoto con Firma Criptográfica
- **ESPEC-005**: Sistema de Bootstrap Remoto
- **NIST SP 800-53 SI-7**: Integridad de Software
- **NIST SP 800-53 SI-10**: Validación de Información
- **ISO/IEC 27001:2022 A.8.28**: Pruebas de Seguridad en el Desarrollo

## 🔧 DEPENDENCIAS TÉCNICAS

```json
{
  "dependencies": {
    "crypto": "builtin"
  }
}
```
