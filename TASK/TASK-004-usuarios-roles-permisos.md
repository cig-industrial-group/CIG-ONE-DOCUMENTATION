# 📝 TAREA-004: Gestión de Usuarios, Roles y Permisos Granulares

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
- CSS: Tailwind CSS 4
- Componentes UI: shadcn/ui (latest)
- Hash de Contraseñas: @node-rs/argon2 (latest)
- JWT: jose (latest)
- Estado: React Query (latest)
- Runtime: Bun (latest)

## 🛡️ PRINCIPIOS FUNDAMENTALES

1. **Fail-Fast**: Si un usuario no tiene permiso explícito, la operación se deniega inmediatamente
2. **Defensa en Profundidad**: Validación de permisos en middleware + servicio + capa de datos
3. **SOLID**: SRP (cada servicio hace una cosa), OCP (permisos extensibles sin modificar código base), ISP (interfaces segregadas por rol)
4. **Trazabilidad Absoluta**: Cada intento de acceso (permitido o denegado) se audita
5. **Principio de Mínimo Privilegio**: Los usuarios solo tienen los permisos estrictamente necesarios

## 🚫 PROHIBICIONES ABSOLUTAS

- Omitir la guardia `requerirPermiso` en cualquier endpoint protegido
- Retornar filas crudas de la BD (exponer `passwordHash`, `internalNotes`, etc.)
- Hardcodear permisos en rutas API (deben venir de la BD)
- Permitir que un usuario modifique sus propios permisos
- Usar roles hardcodeados en código (deben ser configurables en BD)
- Mezclar lógica de autorización con lógica de negocio

## 🎯 MISIÓN

Implementar el modelo de control de acceso basado en permisos granulares con formato `<ambito>.<recurso>.<accion>`. Crear un middleware reutilizable `requerirPermiso` que valide permisos antes de ejecutar cualquier lógica, y servicios para gestión de usuarios y roles con proyección pública (nunca exponer datos sensibles).

## 📁 ARCHIVOS ESPERADOS

```
/src/core/auth
├── middleware/
│   └── requerirPermiso.ts
├── types/
│   └── permission.types.ts
└── utils/
    └── permission-checker.ts

/src/core/users
├── services/
│   ├── user.service.ts
│   ├── role.service.ts
│   └── permission.service.ts
├── dto/
│   ├── user.dto.ts
│   └── role.dto.ts
└── api/
    ├── users/
    │   ├── route.ts
    │   └── [id]/
    │       └── route.ts
    └── roles/
        ├── route.ts
        └── [id]/
            └── route.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA

### permission.types.ts

```typescript
// Formato: <ambito>.<recurso>.<accion>
// Ejemplos: "core.users.read", "core.users.write", "manufacturing.orders.create"

export type Permission = 
  | 'core.users.read'
  | 'core.users.write'
  | 'core.users.delete'
  | 'core.roles.read'
  | 'core.roles.write'
  | 'core.roles.delete'
  | 'core.audit.read'
  | 'core.config.read'
  | 'core.config.write'
  | 'core.modules.install'
  | 'core.modules.uninstall'
  | 'core.license.manage';

export interface PermissionContext {
  userId: string;
  permissions: Permission[];
  roleId: string;
}
```

### requerirPermiso.ts (Middleware)

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { validateSession } from '@/core/auth/services/session.service';
import { hasPermission } from '@/core/auth/utils/permission-checker';
import { registrarEventoAuditoria } from '@/core/audit/services/audit-logger.service';
import { Permission } from '@/core/auth/types/permission.types';

export function requerirPermiso(requiredPermission: Permission) {
  return async function middleware(
    request: NextRequest,
    handler: (req: NextRequest, ctx: any) => Promise<NextResponse>
  ) {
    // 1. Validar sesión
    const token = request.cookies.get('session_token')?.value;
    if (!token) {
      return NextResponse.json({ error: 'No autenticado' }, { status: 401 });
    }

    const user = await validateSession(token);
    if (!user) {
      return NextResponse.json({ error: 'Sesión inválida o expirada' }, { status: 401 });
    }

    // 2. Validar permiso
    const role = await prisma.role.findUnique({ where: { id: user.roleId } });
    if (!role || !hasPermission(role.permissions as Permission[], requiredPermission)) {
      // Registrar intento de acceso denegado
      await registrarEventoAuditoria({
        userId: user.id,
        action: 'PERMISSION_DENIED',
        resource: request.nextUrl.pathname,
        metadata: { requiredPermission, method: request.method },
        ipAddress: request.headers.get('x-forwarded-for') || 'unknown',
      });

      return NextResponse.json({ error: 'Permiso denegado' }, { status: 403 });
    }

    // 3. Adjuntar contexto de usuario al request
    const context = {
      userId: user.id,
      permissions: role.permissions as Permission[],
      roleId: user.roleId,
    };

    // 4. Ejecutar handler con contexto
    return handler(request, { context });
  };
}
```

### permission-checker.ts

```typescript
import { Permission } from '../types/permission.types';

export function hasPermission(
  userPermissions: Permission[],
  requiredPermission: Permission
): boolean {
  // Wildcard: "core.*" otorga todos los permisos del ámbito "core"
  if (userPermissions.includes('*' as Permission)) return true;
  
  const [ambito] = requiredPermission.split('.');
  if (userPermissions.includes(`${ambito}.*` as Permission)) return true;
  
  return userPermissions.includes(requiredPermission);
}
```

### user.service.ts (Ejemplo de proyección pública)

```typescript
import { prisma } from '@/lib/prisma';
import { hashPassword } from '@/core/auth/services/password.service';
import { UserDto } from '../dto/user.dto';

export class UserService {
  async createUser(data: { email: string; password: string; fullName: string; roleId: string }): Promise<UserDto> {
    const passwordHash = await hashPassword(data.password);
    
    const user = await prisma.user.create({
      data: {
        email: data.email,
        passwordHash,
        fullName: data.fullName,
        roleId: data.roleId,
        requiresPasswordChange: true,
      },
      include: { role: true },
    });

    // PROYECCIÓN PÚBLICA: Nunca retornar passwordHash
    return {
      id: user.id,
      email: user.email,
      fullName: user.fullName,
      roleId: user.roleId,
      roleName: user.role.name,
      requiresPasswordChange: user.requiresPasswordChange,
      isActive: user.isActive,
      createdAt: user.createdAt,
    };
  }

  async getUserById(id: string): Promise<UserDto | null> {
    const user = await prisma.user.findUnique({
      where: { id, deletedAt: null },
      include: { role: true },
    });

    if (!user) return null;

    return {
      id: user.id,
      email: user.email,
      fullName: user.fullName,
      roleId: user.roleId,
      roleName: user.role.name,
      requiresPasswordChange: user.requiresPasswordChange,
      isActive: user.isActive,
      createdAt: user.createdAt,
    };
  }
}
```

### user.dto.ts

```typescript
export interface UserDto {
  id: string;
  email: string;
  fullName: string;
  roleId: string;
  roleName: string;
  requiresPasswordChange: boolean;
  isActive: boolean;
  createdAt: Date;
}
```

## ✅ CRITERIOS DE ACEPTACIÓN

1. ✅ Middleware `requerirPermiso` intercepta requests y valida JWT + permisos del rol
2. ✅ Las rutas API delegan lógica a servicios; el middleware solo valida y pasa contexto
3. ✅ Proyección pública: Las respuestas nunca retornan `passwordHash`, `internalNotes` u otros campos sensibles
4. ✅ Cada intento de acceso denegado se registra en `AuditLog` con `action: 'PERMISSION_DENIED'`
5. ✅ Soporte para wildcards en permisos (ej: `"core.*"` otorga todos los permisos del ámbito)
6. ✅ Validación de permisos en tres capas: middleware → servicio → (opcionalmente) repositorio
7. ✅ Endpoints protegidos:
   - `GET /api/users` requiere `core.users.read`
   - `POST /api/users` requiere `core.users.write`
   - `DELETE /api/users/[id]` requiere `core.users.delete`
8. ✅ Usuario no puede modificar sus propios permisos (validación en servicio)
9. ✅ Roles del sistema (`SUPER_ADMIN`, `ADMIN`, `USER`) no pueden ser eliminados (`isSystem: true`)
10. ✅ Todos los servicios siguen SRP: `UserService`, `RoleService`, `PermissionService` separados

## 📚 REFERENCIAS NORMATIVAS

- **ADR-005**: Control de Acceso por Permisos Granulares
- **ESPEC-003**: Matriz de Permisos y Roles
- **NIST SP 800-53 AC-3**: Control de Acceso
- **NIST SP 800-53 AC-6**: Mínimo Privilegio
- **OWASP ASVS 4.1**: Control de Acceso

## 🔧 DEPENDENCIAS TÉCNICAS

```json
{
  "dependencies": {
    "@prisma/client": "^5.8.0"
  }
}
```
