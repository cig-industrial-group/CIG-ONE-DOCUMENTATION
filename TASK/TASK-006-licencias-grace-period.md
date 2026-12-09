# 📝 TAREA-006: Sistema de Licencias con Validación Online y Grace Period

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

1. **Fail-Fast**: Si la licencia es inválida y se agotó el grace period, el sistema bloquea operaciones de negocio
2. **Defensa en Profundidad**: Validación online + caché local + grace period
3. **Trazabilidad Absoluta**: Cada verificación de licencia (éxito o fallo) se audita
4. **Disponibilidad Controlada**: Grace period de 72h permite operación temporal si el servidor de licencias cae

## 🚫 PROHIBICIONES ABSOLUTAS

- Permitir operaciones de negocio con licencia inválida y grace period agotado
- Hardcodear el grace period (debe ser configurable)
- Omitir registro de auditoría en verificaciones de licencia
- Cachear estado de licencia por más de 1 hora
- Permitir manipulación local del estado de licencia

## 🎯 MISIÓN

Implementar la validación de licencias contra el Sistema B (gestión comercial), gestionando el estado operativo y el período de gracia de 72h. Si la licencia es inválida y se agotó el grace period, el sistema bloquea todas las operaciones de negocio (excepto auditoría y recuperación).

## 📁 ARCHIVOS ESPERADOS

```
/src/core/licensing
├── services/
│   ├── license.service.ts
│   └── license-cache.service.ts
├── middleware/
│   └── license-guard.ts
├── types/
│   └── license.types.ts
└── utils/
    └── grace-period-calculator.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA

### license.types.ts

```typescript
export interface LicenseStatus {
  isValid: boolean;
  licenseKey: string;
  companyName: string;
  expiresAt: string | null; // null = perpetua
  lastValidatedAt: string;
  gracePeriodEndsAt: string | null;
  modules: string[]; // Módulos licenciados
}

export interface LicenseValidationResult {
  status: 'VALID' | 'INVALID' | 'EXPIRED' | 'NETWORK_ERROR';
  license?: LicenseStatus;
  error?: string;
}
```

### grace-period-calculator.ts

```typescript
const GRACE_PERIOD_HOURS = 72;

export function calculateGracePeriodEnd(lastValidatedAt: Date): Date {
  return new Date(lastValidatedAt.getTime() + GRACE_PERIOD_HOURS * 60 * 60 * 1000);
}

export function isGracePeriodActive(lastValidatedAt: Date): boolean {
  const graceEnd = calculateGracePeriodEnd(lastValidatedAt);
  return new Date() < graceEnd;
}
```

### license-cache.service.ts

```typescript
import { prisma } from '@/lib/prisma';
import { LicenseStatus } from '../types/license.types';

const CACHE_TTL = 60 * 60 * 1000; // 1 hora

export class LicenseCacheService {
  private cachedStatus: LicenseStatus | null = null;
  private cacheTimestamp = 0;

  async getCachedStatus(): Promise<LicenseStatus | null> {
    if (this.cachedStatus && Date.now() - this.cacheTimestamp < CACHE_TTL) {
      return this.cachedStatus;
    }

    // Fallback a BD
    const config = await prisma.systemConfig.findUnique({
      where: { key: 'license_status' },
    });

    if (config) {
      this.cachedStatus = JSON.parse(config.value);
      this.cacheTimestamp = Date.now();
      return this.cachedStatus;
    }

    return null;
  }

  async updateCache(status: LicenseStatus): Promise<void> {
    this.cachedStatus = status;
    this.cacheTimestamp = Date.now();

    await prisma.systemConfig.upsert({
      where: { key: 'license_status' },
      update: { value: JSON.stringify(status) },
      create: {
        key: 'license_status',
        value: JSON.stringify(status),
      },
    });
  }
}
```

### license.service.ts

```typescript
import { BootstrapService } from '@/core/bootstrap/services/bootstrap.service';
import { LicenseCacheService } from './license-cache.service';
import { LicenseValidationResult } from '../types/license.types';
import { isGracePeriodActive } from '../utils/grace-period-calculator';
import { registrarEventoAuditoria } from '@/core/audit/services/audit-logger.service';

export class LicenseService {
  private bootstrapService = new BootstrapService();
  private cacheService = new LicenseCacheService();

  async validateLicense(): Promise<LicenseValidationResult> {
    try {
      // 1. Obtener URL de validación del bootstrap
      const config = await this.bootstrapService.getConfig();
      const validationUrl = config.licenseValidationUrl;

      // 2. Validar online contra Sistema B
      const response = await fetch(validationUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          licenseKey: process.env.LICENSE_KEY,
          instanceId: process.env.INSTANCE_ID,
        }),
      });

      if (!response.ok) {
        throw new Error('Servidor de licencias no disponible');
      }

      const result = await response.json();

      // 3. Actualizar caché con estado válido
      await this.cacheService.updateCache(result.license);

      // 4. Registrar éxito en auditoría
      await registrarEventoAuditoria({
        userId: null,
        action: 'LICENSE_VALIDATED',
        resource: 'license',
        metadata: { companyName: result.license.companyName },
        ipAddress: 'system',
      });

      return { status: 'VALID', license: result.license };
    } catch (error) {
      // 5. Error de red: verificar grace period
      const cachedStatus = await this.cacheService.getCachedStatus();

      if (cachedStatus && isGracePeriodActive(new Date(cachedStatus.lastValidatedAt))) {
        await registrarEventoAuditoria({
          userId: null,
          action: 'LICENSE_GRACE_PERIOD_ACTIVE',
          resource: 'license',
          metadata: { error: error.message },
          ipAddress: 'system',
        });

        return { status: 'VALID', license: cachedStatus };
      }

      // 6. Grace period agotado o sin caché
      await registrarEventoAuditoria({
        userId: null,
        action: 'LICENSE_VALIDATION_FAILED',
        resource: 'license',
        metadata: { error: error.message },
        ipAddress: 'system',
      });

      return { status: 'NETWORK_ERROR', error: error.message };
    }
  }

  async isLicenseActive(): Promise<boolean> {
    const result = await this.validateLicense();
    return result.status === 'VALID';
  }
}
```

### license-guard.ts (Middleware)

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { LicenseService } from '../services/license.service';

const licenseService = new LicenseService();

export async function licenseGuard(
  request: NextRequest,
  handler: (req: NextRequest) => Promise<NextResponse>
) {
  const isActive = await licenseService.isLicenseActive();

  if (!isActive) {
    return NextResponse.json(
      { error: 'Licencia inválida o período de gracia agotado' },
      { status: 402 } // Payment Required
    );
  }

  return handler(request);
}
```

## ✅ CRITERIOS DE ACEPTACIÓN

1. ✅ Validación online contra el Sistema B (URL obtenida del bootstrap)
2. ✅ Almacenamiento seguro del último estado válido en caché (memoria + BD)
3. ✅ Grace period de 72h calculado desde `lastValidatedAt`
4. ✅ Fail-Fast: Si la licencia es inválida y se agotó el grace period, se retorna 402
5. ✅ Cada verificación (éxito, fallo, grace period activo) se registra en `AuditLog`
6. ✅ Middleware `licenseGuard` aplicable a rutas de negocio
7. ✅ Rutas de auditoría y recuperación NO requieren licencia válida
8. ✅ Caché con TTL de 1 hora (no más)
9. ✅ TypeScript estricto: todos los tipos definidos
10. ✅ Servicio testeable con inyección de dependencias

## 📚 REFERENCIAS NORMATIVAS

- **ADR-002**: Sistema de Licencias con Validación Online y Grace Period
- **ESPEC-006**: Sistema de Licencias
- **ISO/IEC 27001:2022 A.8.15**: Seguridad en el Desarrollo
- **NIST SP 800-53 AC-3**: Control de Acceso

## 🔧 DEPENDENCIAS TÉCNICAS

```json
{
  "dependencies": {
    "@prisma/client": "^5.8.0"
  }
}
```
