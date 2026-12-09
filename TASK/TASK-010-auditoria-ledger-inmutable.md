# 📝 TAREA-010: Sistema de Auditoría (Ledger Inmutable)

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

1. **Inmutabilidad**: Los registros de auditoría NUNCA se modifican ni eliminan
2. **Trazabilidad Absoluta**: Todo evento crítico del sistema debe quedar registrado
3. **Forense Digital**: La estructura de datos debe permitir reconstrucción completa de eventos
4. **Integridad**: Cada registro incluye timestamp, IP, usuario y contexto completo
5. **Rendimiento**: Índices optimizados para consultas de auditoría sin afectar operaciones normales

## 🚫 PROHIBICIONES ABSOLUTAS

- Permitir operaciones UPDATE en la tabla AuditLog
- Permitir operaciones DELETE en la tabla AuditLog
- Omitir campos obligatorios (userId, action, ipAddress, timestamp)
- Almacenar datos sensibles en metadata sin encriptación
- Usar la auditoría como mecanismo de logging de aplicación (solo eventos de seguridad/negocio)
- Consultar auditoría sin autenticación y permisos específicos
- Hardcodear eventos de auditoría (deben ser extensibles)

## 🎯 MISIÓN

Implementar el sistema de auditoría con ledger inmutable que registre todos los eventos críticos del sistema. Crear un servicio reutilizable `registrarEventoAuditoria` que sea invocado automáticamente por middlewares y servicios. Garantizar que la tabla sea append-only a nivel de aplicación y optimizada para consultas forenses.

## 📁 ARCHIVOS ESPERADOS

```
/src/core/audit
├── services/
│   ├── audit-logger.service.ts
│   └── audit-query.service.ts
├── types/
│   └── audit.types.ts
├── middleware/
│   └── audit-middleware.ts
└── api/
    └── audit-logs/
        ├── route.ts
        └── [id]/
            └── route.ts

/prisma
└── schema.prisma (actualizar modelo AuditLog)
```

## 📋 IMPLEMENTACIÓN DETALLADA

### audit.types.ts

```typescript
export type AuditAction = 
  // Autenticación
  | 'USER_LOGIN_SUCCESS'
  | 'USER_LOGIN_FAILED'
  | 'USER_LOGOUT'
  | 'SESSION_REVOKED'
  | 'PASSWORD_CHANGED'
  | 'SETUP_COMPLETED'
  // Autorización
  | 'PERMISSION_GRANTED'
  | 'PERMISSION_DENIED'
  // Licencias
  | 'LICENSE_VALIDATED'
  | 'LICENSE_VALIDATION_FAILED'
  | 'LICENSE_GRACE_PERIOD_ACTIVE'
  | 'LICENSE_EXPIRED'
  // Módulos
  | 'MODULE_INSTALLED'
  | 'MODULE_UNINSTALLED'
  | 'MODULE_ACTIVATED'
  | 'MODULE_DEACTIVATED'
  | 'MODULE_CHECKSUM_MISMATCH'
  | 'MODULE_SIGNATURE_INVALID'
  | 'MODULE_INSTALLATION_FAILED'
  // Bootstrap
  | 'BOOTSTRAP_FETCH_FAILED'
  | 'BOOTSTRAP_SIGNATURE_INVALID'
  | 'BOOTSTRAP_CONFIG_EXPIRED'
  // Usuarios
  | 'USER_CREATED'
  | 'USER_UPDATED'
  | 'USER_DEACTIVATED'
  | 'USER_REACTIVATED'
  | 'USER_DELETED'
  // Roles
  | 'ROLE_CREATED'
  | 'ROLE_UPDATED'
  | 'ROLE_DELETED'
  // Genéricos
  | 'DATA_CREATED'
  | 'DATA_UPDATED'
  | 'DATA_DELETED'
  | 'DATA_RESTORED';

export interface AuditEvent {
  userId: string | null; // null para eventos del sistema
  action: AuditAction;
  resource: string; // Formato: "tipo:id" (ej: "user:123", "module:manufacturing")
  metadata?: Record<string, any>; // Información contextual adicional
  ipAddress: string;
  userAgent?: string;
  timestamp?: Date; // Si no se proporciona, se usa la actual
}

export interface AuditLogEntry {
  id: string;
  userId: string | null;
  action: AuditAction;
  resource: string;
  metadata: any;
  ipAddress: string;
  userAgent: string | null;
  timestamp: Date;
}

export interface AuditQueryFilters {
  userId?: string;
  action?: AuditAction | AuditAction[];
  resource?: string;
  startDate?: Date;
  endDate?: Date;
  ipAddress?: string;
  limit?: number;
  offset?: number;
}
```

### audit-logger.service.ts

```typescript
import { prisma } from '@/lib/prisma';
import { AuditEvent, AuditLogEntry } from '../types/audit.types';

export class AuditLoggerService {
  async registrarEvento(event: AuditEvent): Promise<AuditLogEntry> {
    // Validar campos obligatorios
    if (!event.action) {
      throw new Error('El campo "action" es obligatorio');
    }
    if (!event.resource) {
      throw new Error('El campo "resource" es obligatorio');
    }
    if (!event.ipAddress) {
      throw new Error('El campo "ipAddress" es obligatorio');
    }

    // Crear registro (INSERT único, sin UPDATE ni DELETE)
    const logEntry = await prisma.auditLog.create({
      data: {
        userId: event.userId,
        action: event.action,
        resource: event.resource,
        metadata: event.metadata || {},
        ipAddress: event.ipAddress,
        userAgent: event.userAgent || null,
        timestamp: event.timestamp || new Date(),
      },
    });

    return logEntry;
  }

  // Función helper para uso en middlewares y servicios
  async log(
    userId: string | null,
    action: AuditEvent['action'],
    resource: string,
    metadata: Record<string, any> = {},
    ipAddress: string,
    userAgent?: string
  ): Promise<void> {
    try {
      await this.registrarEvento({
        userId,
        action,
        resource,
        metadata,
        ipAddress,
        userAgent,
      });
    } catch (error) {
      // CRÍTICO: Si falla la auditoría, registrar en consola pero NO bloquear la operación
      // Esto es una excepción a la regla de "fail-fast" porque la auditoría no debe
      // impedir operaciones de negocio, pero debe ser monitoreada
      console.error('[AUDIT LOGGER ERROR]', error);
      
      // En producción, enviar a un sistema de monitoreo externo (ej: Sentry, DataDog)
      // await externalMonitoringService.captureException(error);
    }
  }
}

// Instancia singleton para uso global
export const auditLogger = new AuditLoggerService();

// Función helper para uso directo
export async function registrarEventoAuditoria(event: AuditEvent): Promise<void> {
  await auditLogger.log(
    event.userId,
    event.action,
    event.resource,
    event.metadata,
    event.ipAddress,
    event.userAgent
  );
}
```

### audit-query.service.ts

```typescript
import { prisma } from '@/lib/prisma';
import { AuditQueryFilters, AuditLogEntry, AuditAction } from '../types/audit.types';

export class AuditQueryService {
  async queryAuditLogs(filters: AuditQueryFilters): Promise<{
    data: AuditLogEntry[];
    total: number;
  }> {
    const where: any = {};

    if (filters.userId) {
      where.userId = filters.userId;
    }

    if (filters.action) {
      if (Array.isArray(filters.action)) {
        where.action = { in: filters.action };
      } else {
        where.action = filters.action;
      }
    }

    if (filters.resource) {
      where.resource = { contains: filters.resource };
    }

    if (filters.startDate || filters.endDate) {
      where.timestamp = {};
      if (filters.startDate) {
        where.timestamp.gte = filters.startDate;
      }
      if (filters.endDate) {
        where.timestamp.lte = filters.endDate;
      }
    }

    if (filters.ipAddress) {
      where.ipAddress = filters.ipAddress;
    }

    const [data, total] = await Promise.all([
      prisma.auditLog.findMany({
        where,
        orderBy: { timestamp: 'desc' },
        take: filters.limit || 100,
        skip: filters.offset || 0,
      }),
      prisma.auditLog.count({ where }),
    ]);

    return { data, total };
  }

  async getAuditLogById(id: string): Promise<AuditLogEntry | null> {
    return prisma.auditLog.findUnique({
      where: { id },
    });
  }

  async getAuditLogsByUser(userId: string, limit = 100): Promise<AuditLogEntry[]> {
    return prisma.auditLog.findMany({
      where: { userId },
      orderBy: { timestamp: 'desc' },
      take: limit,
    });
  }

  async getAuditLogsByAction(action: AuditAction, limit = 100): Promise<AuditLogEntry[]> {
    return prisma.auditLog.findMany({
      where: { action },
      orderBy: { timestamp: 'desc' },
      take: limit,
    });
  }

  async getRecentAuditLogs(hours = 24, limit = 100): Promise<AuditLogEntry[]> {
    const startDate = new Date(Date.now() - hours * 60 * 60 * 1000);
    
    return prisma.auditLog.findMany({
      where: {
        timestamp: { gte: startDate },
      },
      orderBy: { timestamp: 'desc' },
      take: limit,
    });
  }
}
```

### audit-middleware.ts (Middleware para extraer contexto de request)

```typescript
import { NextRequest } from 'next/server';

export interface AuditContext {
  userId: string | null;
  ipAddress: string;
  userAgent: string;
}

export function extractAuditContext(request: NextRequest): AuditContext {
  const ipAddress = 
    request.headers.get('x-forwarded-for')?.split(',')[0].trim() ||
    request.headers.get('x-real-ip') ||
    'unknown';

  const userAgent = request.headers.get('user-agent') || 'unknown';

  // El userId se extrae de la sesión validada en auth-guard
  // Este middleware solo extrae el contexto de red
  return {
    userId: null, // Se actualiza después de validar sesión
    ipAddress,
    userAgent,
  };
}
```

### route.ts (API Endpoint para consultar auditoría)

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { requerirPermiso } from '@/core/auth/middleware/requerirPermiso';
import { AuditQueryService } from '../services/audit-query.service';
import { AuditQueryFilters } from '../types/audit.types';

const auditQueryService = new AuditQueryService();

export const GET = requerirPermiso('core.audit.read', async (
  request: NextRequest,
  { context }
) => {
  try {
    // Extraer filtros de query params
    const searchParams = request.nextUrl.searchParams;
    
    const filters: AuditQueryFilters = {
      userId: searchParams.get('userId') || undefined,
      action: searchParams.get('action') as any || undefined,
      resource: searchParams.get('resource') || undefined,
      startDate: searchParams.get('startDate') 
        ? new Date(searchParams.get('startDate')!) 
        : undefined,
      endDate: searchParams.get('endDate') 
        ? new Date(searchParams.get('endDate')!) 
        : undefined,
      ipAddress: searchParams.get('ipAddress') || undefined,
      limit: searchParams.get('limit') 
        ? parseInt(searchParams.get('limit')!) 
        : 100,
      offset: searchParams.get('offset') 
        ? parseInt(searchParams.get('offset')!) 
        : 0,
    };

    const result = await auditQueryService.queryAuditLogs(filters);

    return NextResponse.json(result);
  } catch (error) {
    console.error('[AUDIT QUERY ERROR]', error);
    return NextResponse.json(
      { error: 'Error al consultar registros de auditoría' },
      { status: 500 }
    );
  }
});
```

### [id]/route.ts (API Endpoint para obtener un registro específico)

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { requerirPermiso } from '@/core/auth/middleware/requerirPermiso';
import { AuditQueryService } from '../../services/audit-query.service';

const auditQueryService = new AuditQueryService();

export const GET = requerirPermiso('core.audit.read', async (
  request: NextRequest,
  { context, params }
) => {
  try {
    const { id } = await params;
    const log = await auditQueryService.getAuditLogById(id);

    if (!log) {
      return NextResponse.json(
        { error: 'Registro de auditoría no encontrado' },
        { status: 404 }
      );
    }

    return NextResponse.json(log);
  } catch (error) {
    console.error('[AUDIT QUERY ERROR]', error);
    return NextResponse.json(
      { error: 'Error al consultar registro de auditoría' },
      { status: 500 }
    );
  }
});
```

### schema.prisma (Actualizar modelo AuditLog)

```prisma
model AuditLog {
  id         String   @id @default(cuid())
  userId     String?
  action     String   // AuditAction type
  resource   String
  metadata   Json     @default("{}")
  ipAddress  String
  userAgent  String?
  timestamp  DateTime @default(now())

  // Índices para consultas eficientes
  @@index([timestamp])
  @@index([userId])
  @@index([action])
  @@index([resource])
  @@index([ipAddress])
  
  // Índice compuesto para consultas comunes
  @@index([userId, timestamp])
  @@index([action, timestamp])
}
```

### Protección a nivel de BD (Crear trigger en PostgreSQL)

```sql
-- Crear trigger para prevenir UPDATE y DELETE en AuditLog
CREATE OR REPLACE FUNCTION prevent_audit_modification()
RETURNS TRIGGER AS $$
BEGIN
  RAISE EXCEPTION 'No se permite modificar registros de auditoría';
  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Trigger para UPDATE
CREATE TRIGGER prevent_audit_update
BEFORE UPDATE ON "AuditLog"
FOR EACH ROW
EXECUTE FUNCTION prevent_audit_modification();

-- Trigger para DELETE
CREATE TRIGGER prevent_audit_delete
BEFORE DELETE ON "AuditLog"
FOR EACH ROW
EXECUTE FUNCTION prevent_audit_modification();
```

## ✅ CRITERIOS DE ACEPTACIÓN

1. ✅ Función `registrarEventoAuditoria` acepta: `userId`, `action`, `resource`, `metadata`, `ipAddress`, `userAgent`, `timestamp`
2. ✅ Modelo de BD es estrictamente append-only (sin operaciones UPDATE/DELETE a nivel de aplicación)
3. ✅ Triggers en PostgreSQL previenen modificación de registros a nivel de BD
4. ✅ Índices optimizados para consultas por timestamp, userId, action, resource, ipAddress
5. ✅ Integración automática en middlewares de autenticación, autorización y licencia
6. ✅ Servicio de consultas con filtros avanzados (rango de fechas, acción, usuario, recurso)
7. ✅ API endpoints protegidos con permiso `core.audit.read`
8. ✅ Manejo de errores: Si falla la auditoría, se registra en consola pero NO bloquea la operación
9. ✅ TypeScript estricto: tipos definidos para todas las acciones de auditoría
10. ✅ Proyección pública: Las respuestas de API no exponen datos sensibles en metadata

## 📚 REFERENCIAS NORMATIVAS

- **ADR-012**: Ledger de Auditoría Inmutable
- **NIST SP 800-53 AU-2**: Event Logging
- **NIST SP 800-53 AU-6**: Audit Record Review, Analysis, and Reporting
- **NIST SP 800-53 AU-9**: Protection of Audit Information
- **ISO/IEC 27001:2022 A.8.15**: Logging
- **OWASP ASVS 7.1**: Logging Requirements

## 🔧 DEPENDENCIAS TÉCNICAS

```json
{
  "dependencies": {
    "@prisma/client": "^5.8.0"
  }
}
```
