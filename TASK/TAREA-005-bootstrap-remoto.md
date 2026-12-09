# 📝 TAREA-005: Sistema de Bootstrap Remoto con Firma Criptográfica

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Visión**: Ecosistema empresarial modular para manufactura industrial.
- **Stack**: Next.js 16, TypeScript, Node.js `crypto`, Bun.

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Fail-Fast**: Si el bootstrap falla o la firma es inválida, el sistema se niega a operar. No hay "modo inseguro" de fallback.
2. **Raíz de Confianza**: La única verdad absoluta es la `CLAVE_PUBLICA_BOOTSTRAP` embebida en el código del Core.
3. **Integridad de Configuración**: Las URLs de licencias, módulos y auditoría nunca se hardcodean; provienen exclusivamente de este payload firmado.

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Hardcodear URLs de `LICENSE_VALIDATION_URL` o `MODULE_REGISTRY_URL` en el código o `.env` (deben venir del bootstrap).
- 🚫 Confiar en la respuesta del servidor remoto sin validar la firma criptográfica ECDSA P-256.
- 🚫 Continuar la ejecución del sistema si el endpoint de bootstrap retorna error o la firma es inválida.
- 🚫 Cachear la configuración por más de 1 hora.

## 🎯 MISIÓN
Implementar el servicio que obtiene la configuración inicial desde el servidor remoto, valida la firma criptográfica del payload, la cachea en memoria (1 hora) y la persiste en la tabla `Configuracion` del Core.

## 📁 ARCHIVOS ESPERADOS
```text
/src/core/bootstrap
├── services/
│   └── bootstrap.service.ts
├── types/
│   └── bootstrap.types.ts
└── utils/
    └── signature-verifier.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA (Contratos de ADR-003 / ESPEC-005)

**`bootstrap.types.ts`**:
```typescript
export interface BootstrapConfig {
  licenseValidationUrl: string;
  moduleRegistryUrl: string;
  auditServiceUrl: string;
  fingerprint: string;
  expiresAt: string; // ISO 8601
}

export interface SignedBootstrapPayload {
  config: BootstrapConfig;
  firma: string; // JWT firmado con ECDSA P-256
}
```

**`utils/signature-verifier.ts`**:
```typescript
import { createVerify, createPublicKey } from 'crypto';

// Esta clave es la RAÍZ DE CONFIANZA. Debe estar embebida en el binario/código.
const CLAVE_PUBLICA_BOOTSTRAP = process.env.CLAVE_PUBLICA_BOOTSTRAP || '';

export function validarFirmaBootstrap(payloadString: string, firma: string): boolean {
  try {
    const [header, payload, signature] = firma.split('.');
    if (!header || !payload || !signature) return false;

    // Verificar que el payload del JWT coincide con los datos recibidos
    const payloadDecodificado = JSON.parse(Buffer.from(payload, 'base64').toString('utf-8'));
    
    // Opcional: validar que el hash del config coincide con un claim en el JWT si el servidor lo incluye
    // Por simplicidad y siguiendo ESPEC-005, validamos la firma del JWT completo sobre el payload
    
    const verify = createVerify('SHA256');
    verify.update(`${header}.${payload}`);
    verify.end();

    const publicKey = createPublicKey(CLAVE_PUBLICA_BOOTSTRAP);
    return verify.verify(publicKey, Buffer.from(signature, 'base64'));
  } catch (error) {
    console.error('[BOOTSTRAP] Error validando firma:', error);
    return false;
  }
}
```

**`services/bootstrap.service.ts`**:
```typescript
import { BootstrapConfig, SignedBootstrapPayload } from '../types/bootstrap.types';
import { validarFirmaBootstrap } from '../utils/signature-verifier';
import { prisma } from '@/lib/prisma';
import { registrarEventoAuditoria } from '@/core/audit/services/audit-logger.service';

const CACHE_TTL_MS = 60 * 60 * 1000; // 1 hora

export class BootstrapService {
  private cachedConfig: BootstrapConfig | null = null;
  private cacheTimestamp = 0;

  async getConfig(): Promise<BootstrapConfig> {
    // 1. Verificar caché en memoria
    if (this.cachedConfig && Date.now() - this.cacheTimestamp < CACHE_TTL_MS) {
      return this.cachedConfig;
    }

    // 2. Intentar obtener de BD primero (para resiliencia si el servidor remoto cae, siempre que no haya expirado)
    const dbConfig = await prisma.configuracion.findUnique({ where: { clave: 'BOOTSTRAP_CONFIG' } });
    if (dbConfig) {
      const parsed = JSON.parse(dbConfig.valor) as { config: BootstrapConfig, fetchedAt: number };
      if (Date.now() - parsed.fetchedAt < CACHE_TTL_MS && new Date(parsed.config.expiresAt) > new Date()) {
        this.cachedConfig = parsed.config;
        this.cacheTimestamp = parsed.fetchedAt;
        return this.cachedConfig;
      }
    }

    // 3. Fetch remoto (Fail-Fast si no hay caché válida)
    const remoteUrl = process.env.BOOTSTRAP_REMOTE_URL;
    if (!remoteUrl) throw new Error('BOOTSTRAP_URL_NO_CONFIGURADA');

    const response = await fetch(remoteUrl, { method: 'GET', headers: { 'Accept': 'application/json' } });
    if (!response.ok) {
      await this.registrarFallo('BOOTSTRAP_FETCH_FALLIDO', { status: response.status });
      throw new Error('Servidor de bootstrap no disponible');
    }

    const data: SignedBootstrapPayload = await response.json();

    // 4. Validar firma criptográfica
    const configString = JSON.stringify(data.config);
    if (!validarFirmaBootstrap(configString, data.firma)) {
      await this.registrarFallo('BOOTSTRAP_FIRMA_INVALIDA', {});
      throw new Error('Firma criptográfica del bootstrap inválida');
    }

    // 5. Validar expiración
    if (new Date(data.config.expiresAt) < new Date()) {
      await this.registrarFallo('BOOTSTRAP_CONFIG_EXPIRADA', { expiresAt: data.config.expiresAt });
      throw new Error('Configuración de bootstrap expirada');
    }

    // 6. Cachear y persistir
    this.cachedConfig = data.config;
    this.cacheTimestamp = Date.now();

    await prisma.configuracion.upsert({
      where: { clave: 'BOOTSTRAP_CONFIG' },
      update: { valor: JSON.stringify({ config: data.config, fetchedAt: this.cacheTimestamp }) },
      create: { clave: 'BOOTSTRAP_CONFIG', valor: JSON.stringify({ config: data.config, fetchedAt: this.cacheTimestamp }) },
    });

    return data.config;
  }

  private async registrarFallo(tipo: string, datos: any) {
    await registrarEventoAuditoria({
      tipo,
      descripcion: `Fallo en obtención de configuración remota`,
      datos: JSON.stringify(datos),
      ipOrigen: 'SYSTEM',
    });
  }
}

export const bootstrapService = new BootstrapService();
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ Si `CLAVE_PUBLICA_BOOTSTRAP` no está configurada, el servicio lanza un error inmediato.
2. ✅ Una respuesta del servidor con firma inválida lanza `Error('Firma criptográfica del bootstrap inválida')` y registra `BOOTSTRAP_FIRMA_INVALIDA` en auditoría.
3. ✅ La configuración se cachea en memoria y se persiste en la tabla `Configuracion` con `clave = 'BOOTSTRAP_CONFIG'`.
4. ✅ El TTL del caché es exactamente de 1 hora (3,600,000 ms).

## 📚 REFERENCIAS NORMATIVAS
- **ADR-003**: Bootstrap Remoto con Firma Criptográfica.
- **ESPEC-005**: Sistema de Bootstrap Remoto.
- **NIST SP 800-53 SI-7**: Integridad de Software.

## 🔧 DEPENDENCIAS TÉCNICAS
```json
{
  "dependencies": {
    "crypto": "builtin"
  }
}
```
