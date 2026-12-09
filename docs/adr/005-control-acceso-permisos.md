# ADR-005: Control de Acceso por Permisos Granulares

## Estado
**✅Aceptado (2026-12-04)**

## Contexto

CIG ONE es un sistema multiusuario donde diferentes roles (administrador, operador de almacén, inspector de calidad, etc.) necesitan acceder a diferentes funcionalidades.

Un modelo de control de acceso basado únicamente en roles (RBAC simple) es insuficiente porque:

- Los roles pueden necesitar permisos específicos que no encajan en una jerarquía simple.
- Los administradores deben poder personalizar los permisos de cada rol sin modificar el código.
- El sistema debe permitir auditoría granular (saber qué permiso específico permitió una acción).

## Decisión

Implementar un modelo de **control de acceso basado en permisos granulares** con las siguientes características:

### Modelo de Datos

- Tabla `Rol` con campo `permisos` (JSON array de strings):

```json
[
  "core.usuarios.ver",
  "core.usuarios.gestionar",
  "manufacturing.almacen.ver"
]
```

Cada permiso sigue el formato:

`<modulo>.<recurso>.<accion>`

### Lógica de Autorización

- **Guardia en cada ruta API:** Cada endpoint protegido invoca `requerirPermiso(request, "permiso.requerido")`.
- **Validación:** La función verifica si el usuario autenticado tiene el permiso requerido en su rol.
- **Respuesta:** Si no tiene el permiso, retorna `403 Forbidden` con payload `PERMISO_INSUFICIENTE`.

### Gestión de Permisos

- **Roles de sistema:** Roles precargados (ej.: `ADMIN_SISTEMA`, `OPERADOR_ALMACEN`) con permisos predefinidos. No se pueden eliminar desde la UI.
- **Roles personalizados:** Los administradores pueden crear roles personalizados y asignar permisos específicos.
- **Matriz de permisos:** La UI muestra una matriz de roles vs. permisos para facilitar la asignación.

## Consecuencias

### Positivas

- **Flexibilidad:** Los administradores pueden personalizar permisos sin modificar el código.
- **Auditoría granular:** Cada acción queda asociada a un permiso específico.
- **Seguridad:** Prevención de escalada de privilegios (un usuario no puede acceder a funcionalidades no autorizadas).

### Negativas

- **Complejidad de gestión:** La matriz de permisos puede volverse grande y difícil de gestionar.
- **Mitigación:** Agrupar permisos por módulo y recurso en la UI.

## Riesgos

- **Permisos huérfanos:** Si se elimina un módulo, sus permisos quedan huérfanos en los roles.
- **Mitigación:** Al desinstalar un módulo, el sistema limpia sus permisos de todos los roles.

## Cumplimiento Normativo

- **NIST SP 800-53 AC-3:** Control de acceso (autorización granular).
- **ISO/IEC 27001 A.8.15:** Control de acceso a la información.
- **OWASP ASVS 4.1:** Verificación de control de acceso (autorización en cada endpoint).

## Alternativas Consideradas y Rechazadas

- **RBAC simple (solo roles, sin permisos granulares):** Rechazado por falta de flexibilidad y auditoría granular.
- **ABAC (Attribute-Based Access Control):** Rechazado por complejidad excesiva para el caso de uso de CIG ONE.
- **ACL (Access Control Lists):** Rechazado porque es más difícil de gestionar y auditar que permisos granulares.