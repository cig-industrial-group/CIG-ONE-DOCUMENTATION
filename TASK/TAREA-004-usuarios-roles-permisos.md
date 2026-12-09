# 📝 TAREA-004: Gestión de Usuarios, Roles y Permisos Granulares

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Stack**: Next.js 16, TypeScript, Prisma.

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Mínimo Privilegio**: Los roles solo tienen los permisos explícitamente asignados en ESPEC-003.
2. **Validación en Capas**: El middleware valida el permiso antes de que la lógica de negocio se ejecute.
3. **Proyección Pública**: Las APIs nunca retornan datos sensibles (ej: `passwordHash`, `datos` crudos de auditoría).

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Usar wildcards (`*`) para asignación de permisos (excepto la lógica interna especial para `ADMIN_SISTEMA` que se maneja como caso único, pero no como string `*` en la BD).
- 🚫 Omitir el middleware `requerirPermiso` en cualquier endpoint que modifique o lea datos.
- 🚫 Permitir que un usuario modifique su propio rol, se desactive a sí mismo o se elimine a sí mismo.
- 🚫 Retornar el objeto `Usuario` de Prisma directamente en la respuesta HTTP.

## 🎯 MISIÓN
Implementar el catálogo exacto de los 19 permisos del Core (ESPEC-003), el middleware `requerirPermiso`, y los servicios de gestión de usuarios con DTOs de proyección pública.

## 📁 ARCHIVOS ESPERADOS
```text
/src/core/auth
├── permissions.ts        // Catálogo de 19 permisos
└── middleware/
    └── requerirPermiso.ts
/src/core/users
├── dto/
│   └── user.dto.ts
└── services/
    └── user.service.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA (Contratos de ESPEC-003)
**`permissions.ts`**:
```typescript
export const PERMISOS_CORE = [
  "core.usuarios.ver", "core.usuarios.gestionar", "core.usuarios.purgar", "core.usuarios.restaurar",
  "core.roles.ver", "core.roles.gestionar", "core.roles.asignar_permisos",
  "core.licencias.ver", "core.licencias.activar", "core.licencias.validar",
  "core.modulos.ver", "core.modulos.gestionar", "core.modulos.purgar",
  "core.configuracion.ver", "core.configuracion.gestionar",
  "core.auditoria.ver", "core.auditoria.exportar",
  "core.papelera.ver", "core.papelera.restaurar", "core.papelera.purgar"
] as const;

export type PermisoCore = typeof PERMISOS_CORE[number];
```

**`middleware/requerirPermiso.ts`**:
```typescript
import { NextRequest, NextResponse } from 'next/server';
import { validateSession } from '@/core/auth/services/session.service';
import { prisma } from '@/lib/prisma';
import { registrarEventoAuditoria } from '@/core/audit/services/audit-logger.service';
import { PermisoCore } from '../permissions';

export function requerirPermiso(permisoRequerido: PermisoCore) {
  return async function (
    request: NextRequest,
    handler: (req: NextRequest, context: { usuarioId: string }) => Promise<NextResponse>
  ) {
    const session = await validateSession();
    if (!session) {
      return NextResponse.json({ error: 'No autenticado' }, { status: 401 });
    }

    const usuario = await prisma.usuario.findUnique({
      where: { id: session.usuarioId },
      include: { rol: true },
    });

    if (!usuario || !usuario.activo) {
      return NextResponse.json({ error: 'Cuenta inactiva' }, { status: 403 });
    }

    // Lógica especial para ADMIN_SISTEMA (tiene todos los permisos)
    const permisos: string[] = usuario.rol.clave === 'ADMIN_SISTEMA' 
      ? ['TODOS'] 
      : JSON.parse(usuario.rol.permisos || '[]');

    if (!permisos.includes('TODOS') && !permisos.includes(permisoRequerido)) {
      await registrarEventoAuditoria({
        tipo: 'PERMISO_DENEGADO',
        descripcion: `Intento de acceso a ${permisoRequerido} sin privilegios`,
        usuarioId: usuario.id,
        usuarioNombre: usuario.nombre,
        ipOrigen: request.headers.get('x-forwarded-for') || 'unknown',
      });
      return NextResponse.json({ error: 'Permiso denegado' }, { status: 403 });
    }

    return handler(request, { usuarioId: usuario.id });
  };
}
```

**`dto/user.dto.ts`** (Proyección Pública):
```typescript
export interface UsuarioPublicoDTO {
  id: string;
  nombre: string;
  correo: string;
  rolClave: string;
  rolNombre: string;
  activo: boolean;
  debeCambiarPassword: boolean;
  ultimoAcceso: Date | null;
}
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ El archivo `permissions.ts` contiene exactamente los permisos listados en ESPEC-003.
2. ✅ Un usuario con rol `AUDITOR` que intente acceder a una ruta protegida por `core.usuarios.gestionar` recibe HTTP 403 y se genera un registro `PERMISO_DENEGADO` en `EventoAuditoria`.
3. ✅ El endpoint `GET /api/usuarios` retorna un array de `UsuarioPublicoDTO`, **sin** el campo `passwordHash` ni `rolId` crudo (solo `rolClave` y `rolNombre`).
4. ✅ El sistema impide que un usuario ejecute `PATCH /api/usuarios/[mi-propio-id]` para cambiar su propio `rolId` o `activo` a false.

## 📚 REFERENCIAS NORMATIVAS
- **ESPEC-003**: Matriz de Permisos y Roles del Core.
- **ADR-005**: Control de Acceso por Permisos Granulares.
- **NIST SP 800-53 AC-3**: Control de Acceso.
- **NIST SP 800-53 AC-6**: Mínimo Privilegio.

## 🔧 DEPENDENCIAS TÉCNICAS
```json
{
  "dependencies": {
    "@prisma/client": "5.9.1"
  }
}
```
