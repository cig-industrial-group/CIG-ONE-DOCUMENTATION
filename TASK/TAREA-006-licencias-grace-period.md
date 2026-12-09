# 📝 TAREA-006: Sistema de Licencias con Validación Online y Grace Period

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Stack**: Next.js 16, TypeScript, Prisma, PostgreSQL.

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Disponibilidad Controlada**: El grace period de 72h permite operación temporal si el servidor de licencias cae, pero no es una puerta trasera para evadir la validación.
2. **Trazabilidad Absoluta**: Cada intento de validación (éxito, fallo, grace period) se registra en `EventoAuditoria`.
3. **Fail-Fast en Negocio**: Si la licencia es inválida y se agotó el grace period, las operaciones de negocio se bloquean (HTTP 402).

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Permitir operaciones de negocio si `activa` es false y el grace period expiró.
- 🚫 Hardcodear la duración del grace period (debe ser una constante nombrada, 72h).
- 🚫 Omitir el registro de auditoría en cualquier resultado de validación.
- 🚫 Resetear `intentosFallidos` sin una validación exitosa previa.

## 🎯 MISIÓN
Implementar el servicio de validación de licencias que consulta al Sistema B (URL obtenida del bootstrap), actualiza el modelo `Licencia` (ESPEC-001) y gestiona la lógica del grace period de 72 horas basada en `ultimaValidacionExitosa`.

## 📁 ARCHIVOS ESPERADOS
```text
/src/core/licensing
├── services/
│   └── license.service.ts
├── middleware/
│   └── license-guard.ts
└── types/
    └── license.types.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA (Contratos de ESPEC-001 / ADR-002)

**`services/license.service.ts`**:
```typescript
import { prisma } from '@/lib/prisma';
import { bootstrapService } from '@/core/bootstrap/services/bootstrap.service';
import { registrarEventoAuditoria } from '@/core/audit/services/audit-logger.service';

const GRACE_PERIOD_MS = 72 * 60 * 60 * 1000; // 72 horas exactas

export class LicenseService {
  async validateAndCheck(): Promise<{ isValid: boolean; reason?: string }> {
    const fingerprint = process.env.INSTANCE_FINGERPRINT;
    if (!fingerprint) throw new Error('INSTANCE_FINGERPRINT no configurado');

    try {
      // 1. Obtener URL de validación del bootstrap
      const config = await bootstrapService.getConfig();
      
      // 2. Validación online contra Sistema B
      const response = await fetch(config.licenseValidationUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ fingerprint }),
      });

      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      
      const data = await response.json();
      
      // 3. Actualizar BD con estado válido
      await prisma.licencia.upsert({
        where: { clave: data.clave },
        update: {
          activa: true,
          ultimaValidacion: new Date(),
          ultimaValidacionExitosa: new Date(),
          intentosFallidos: 0,
          jwtFirmado: data.jwtFirmado,
        },
        create: {
          clave: data.clave,
          empresa: data.empresa,
          tipo: data.tipo,
          modulos: JSON.stringify(data.modulos),
          fechaInicio: new Date(data.fechaInicio),
          fechaExpiracion: data.fechaExpiracion ? new Date(data.fechaExpiracion) : null,
          jwtFirmado: data.jwtFirmado,
          fingerprint,
          activa: true,
          ultimaValidacion: new Date(),
          ultimaValidacionExitosa: new Date(),
          intentosFallidos: 0,
        },
      });

      await registrarEventoAuditoria({
        tipo: 'LICENCIA_VALIDADA_EXITO',
        descripcion: 'Validación de licencia exitosa contra el servidor central',
        ipOrigen: 'SYSTEM',
      });

      return { isValid: true };

    } catch (error) {
      // 4. Fallo de red o servidor: verificar Grace Period
      const licencia = await prisma.licencia.findFirst({
        where: { fingerprint, activa: true },
        orderBy: { ultimaValidacionExitosa: 'desc' },
      });

      if (licencia && licencia.ultimaValidacionExitosa) {
        const tiempoTranscurrido = Date.now() - licencia.ultimaValidacionExitosa.getTime();
        
        if (tiempoTranscurrido < GRACE_PERIOD_MS) {
          await registrarEventoAuditoria({
            tipo: 'LICENCIA_EN_GRACE_PERIOD',
            descripcion: `Operando en período de gracia. Fallo de validación online.`,
            datos: JSON.stringify({ error: (error as Error).message }),
            ipOrigen: 'SYSTEM',
          });
          return { isValid: true, reason: 'GRACE_PERIOD' };
        }
      }

      // 5. Grace period expirado o sin licencia previa
      await prisma.licencia.updateMany({
        where: { fingerprint },
        data: { 
          activa: false, 
          intentosFallidos: { increment: 1 },
          ultimaValidacion: new Date()
        },
      });

      await registrarEventoAuditoria({
        tipo: 'LICENCIA_VALIDACION_FALLIDA',
        descripcion: 'Licencia inválida y período de gracia agotado',
        datos: JSON.stringify({ error: (error as Error).message }),
        ipOrigen: 'SYSTEM',
      });

      return { isValid: false, reason: 'EXPIRED_OR_INVALID' };
    }
  }
}

export const licenseService = new LicenseService();
```

**`middleware/license-guard.ts`**:
```typescript
import { NextRequest, NextResponse } from 'next/server';
import { licenseService } from '../services/license.service';

export async function licenseGuard(
  request: NextRequest,
  handler: (req: NextRequest) => Promise<NextResponse>
) {
  // Excepción: Las rutas de auditoría y configuración no requieren licencia activa
  if (request.nextUrl.pathname.startsWith('/api/auditoria') || 
      request.nextUrl.pathname.startsWith('/api/configuracion')) {
    return handler(request);
  }

  const { isValid, reason } = await licenseService.validateAndCheck();

  if (!isValid) {
    return NextResponse.json(
      { error: 'Licencia inválida o período de gracia agotado. Contacte al proveedor.' },
      { status: 402 } // Payment Required
    );
  }

  return handler(request);
}
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ Si la validación online falla, el sistema consulta `ultimaValidacionExitosa`. Si han pasado < 72h, retorna `{ isValid: true, reason: 'GRACE_PERIOD' }`.
2. ✅ Si han pasado > 72h, actualiza `activa: false`, incrementa `intentosFallidos` y retorna `{ isValid: false }`.
3. ✅ El middleware `licenseGuard` retorna HTTP 402 cuando `isValid` es false, bloqueando la ejecución del `handler`.
4. ✅ Cada escenario (éxito, grace period, fallo) registra el `tipo` de evento correspondiente en `EventoAuditoria`.

## 📚 REFERENCIAS NORMATIVAS
- **ADR-002**: Sistema de Licencias con Validación Online y Grace Period.
- **ESPEC-001**: Modelo `Licencia` (campos `ultimaValidacionExitosa`, `intentosFallidos`).
- **ISO/IEC 27001 A.8.15**: Integridad de software y control de licencias.
