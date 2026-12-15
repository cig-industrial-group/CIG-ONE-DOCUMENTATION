# ESPEC-003: Matriz de Permisos y Roles del Core

## Propósito

Definir la matriz completa de permisos del Core de CIG ONE, su nomenclatura, asignación a roles de sistema y reglas de gestión.

Esta especificación es la **fuente de verdad** para:

- El seed inicial de la base de datos (`prisma/seed.ts`).
- El catálogo del frontend (`src/modulos/autenticacion/permisos.ts`).
- Los scripts de migración puntual para bases existentes.
- La matriz de roles visible en la UI.

## Principios de Diseño

1. **Nomenclatura estandarizada**: `<ambito>.<recurso>.<accion>`.
2. **Mínimo privilegio**: Cada rol recibe solo los permisos necesarios para su función.
3. **Roles de sistema inmutables**: Los roles precargados no se pueden eliminar desde la UI.
4. **Permisos granulares**: Cada acción crítica tiene su propio permiso.
5. **Sincronización tripartita**: Seed, catálogo frontend y migración puntual deben permanecer sincronizados.

## Nomenclatura de Permisos

### Formato

`<ambito>.<recurso>.<accion>`

### Ámbitos

| Ámbito     | Descripción                                                                                       |
| ---------- | ------------------------------------------------------------------------------------------------- |
| `core`     | Funcionalidades del Core (autenticación, usuarios, licencias, módulos, configuración, auditoría). |
| `<modulo>` | Funcionalidades específicas de un módulo (ej: `manufacturing`, `iqc`, `supply`).                  |

### Acciones Estándar

| Acción      | Significado                                       |
| ----------- | ------------------------------------------------- |
| `ver`       | Consulta (lectura) del recurso.                   |
| `gestionar` | Creación, modificación y eliminación del recurso. |
| `crear`     | Solo creación (cuando se separa de gestionar).    |
| `editar`    | Solo modificación.                                |
| `eliminar`  | Solo eliminación.                                 |
| `liberar`   | Acción específica (ej: liberación OQC).           |
| `purgar`    | Eliminación definitiva de papelera.               |
| `restaurar` | Restauración desde papelera.                      |
| `activar`   | Activación de licencia/módulo.                    |
| `validar`   | Validación de licencia.                           |
| `descargar` | Descarga de módulo.                               |
| `exportar`  | Exportación de datos.                             |
| `importar`  | Importación de datos.                             |

## Catálogo de Permisos del Core

### Permisos del Ámbito `core`

\`\`\`typescript
export const PERMISOS_CORE = [
// ═══════════════════════════════════════════════════
// USUARIOS
// ═══════════════════════════════════════════════════
"core.usuarios.ver", // Ver listado de usuarios
"core.usuarios.gestionar", // Crear, editar, desactivar usuarios
"core.usuarios.purgar", // Purgar usuarios de papelera
"core.usuarios.restaurar", // Restaurar usuarios desde papelera

// ═══════════════════════════════════════════════════
// ROLES
// ═══════════════════════════════════════════════════
"core.roles.ver", // Ver listado de roles
"core.roles.gestionar", // Crear, editar roles personalizados
"core.roles.asignar_permisos", // Asignar permisos a roles

// ═══════════════════════════════════════════════════
// LICENCIAS
// ═══════════════════════════════════════════════════
"core.licencias.ver", // Ver estado de licencia actual
"core.licencias.activar", // Activar nueva licencia
"core.licencias.validar", // Forzar validación manual

// ═══════════════════════════════════════════════════
// MÓDULOS
// ═══════════════════════════════════════════════════
"core.modulos.ver", // Ver módulos disponibles e instalados
"core.modulos.gestionar", // Descargar, actualizar, desactivar módulos
"core.modulos.purgar", // Desinstalar módulo completamente

// ═══════════════════════════════════════════════════
// CONFIGURACIÓN
// ═══════════════════════════════════════════════════
"core.configuracion.ver", // Ver configuración del sistema
"core.configuracion.gestionar", // Modificar configuración (bootstrap, etc.)

// ═══════════════════════════════════════════════════
// AUDITORÍA
// ═══════════════════════════════════════════════════
"core.auditoria.ver", // Ver ledger de auditoría
"core.auditoria.exportar", // Exportar eventos de auditoría

// ═══════════════════════════════════════════════════
// PAPELERA GLOBAL
// ═══════════════════════════════════════════════════
"core.papelera.ver", // Ver papelera del Core
"core.papelera.restaurar", // Restaurar entidades del Core
"core.papelera.purgar", // Purgar entidades del Core
] as const;
\`\`\`

**Total**: 19 permisos del Core.

## Roles de Sistema Precargados

### 1. `ADMIN_SISTEMA`

**Descripción**: Administrador con acceso total al sistema.

**Características**:

- Rol de sistema (no eliminable).
- Tiene todos los permisos del Core (`TODOS`).
- Puede gestionar usuarios, roles, licencias, módulos y configuración.
- Es el único rol que puede activar licencias y descargar módulos.

**Permisos**: `TODOS` (todos los permisos del Core + todos los permisos de módulos instalados).

### 2. `ADMIN_OPERACIONES`

**Descripción**: Administrador operativo sin acceso a licencias ni configuración crítica.

**Características**:

- Rol de sistema (no eliminable).
- Puede gestionar usuarios y módulos, pero NO licencias ni configuración de bootstrap.
- Ideal para supervisores de planta.

**Permisos**:

\`\`\`json
[
"core.usuarios.ver",
"core.usuarios.gestionar",
"core.roles.ver",
"core.modulos.ver",
"core.modulos.gestionar",
"core.auditoria.ver",
"core.auditoria.exportar",
"core.papelera.ver",
"core.papelera.restaurar"
]
\`\`\`

### 3. `AUDITOR`

**Descripción**: Rol de solo lectura para auditorías internas o externas.

**Características**:

- Rol de sistema (no eliminable).
- Solo puede consultar, nunca modificar.
- Ideal para auditores ISO, consultores externos.

**Permisos**:

\`\`\`json
[
"core.usuarios.ver",
"core.roles.ver",
"core.licencias.ver",
"core.modulos.ver",
"core.configuracion.ver",
"core.auditoria.ver",
"core.auditoria.exportar",
"core.papelera.ver"
]
\`\`\`

### 4. `OPERADOR_BASE`

**Descripción**: Rol mínimo para operadores que solo consumen módulos.

**Características**:

- Rol de sistema (no eliminable).
- No tiene permisos del Core (excepto los implícitos como cambiar su propia contraseña).
- Los permisos de módulos se asignan según el rol específico del módulo.

**Permisos del Core**: `[]` (vacío).

## Matriz de Asignación (Core)

| Permiso                        | ADMIN_SISTEMA | ADMIN_OPERACIONES | AUDITOR | OPERADOR_BASE |
| ------------------------------ | :-----------: | :---------------: | :-----: | :-----------: |
| `core.usuarios.ver`            |      ✅       |        ✅         |   ✅    |      ❌       |
| `core.usuarios.gestionar`      |      ✅       |        ✅         |   ❌    |      ❌       |
| `core.usuarios.purgar`         |      ✅       |        ❌         |   ❌    |      ❌       |
| `core.usuarios.restaurar`      |      ✅       |        ✅         |   ❌    |      ❌       |
| `core.roles.ver`               |      ✅       |        ✅         |   ✅    |      ❌       |
| `core.roles.gestionar`         |      ✅       |        ❌         |   ❌    |      ❌       |
| `core.roles.asignar_permisos`  |      ✅       |        ❌         |   ❌    |      ❌       |
| `core.licencias.ver`           |      ✅       |        ❌         |   ✅    |      ❌       |
| `core.licencias.activar`       |      ✅       |        ❌         |   ❌    |      ❌       |
| `core.licencias.validar`       |      ✅       |        ❌         |   ❌    |      ❌       |
| `core.modulos.ver`             |      ✅       |        ✅         |   ✅    |      ❌       |
| `core.modulos.gestionar`       |      ✅       |        ✅         |   ❌    |      ❌       |
| `core.modulos.purgar`          |      ✅       |        ❌         |   ❌    |      ❌       |
| `core.configuracion.ver`       |      ✅       |        ❌         |   ✅    |      ❌       |
| `core.configuracion.gestionar` |      ✅       |        ❌         |   ❌    |      ❌       |
| `core.auditoria.ver`           |      ✅       |        ✅         |   ✅    |      ❌       |
| `core.auditoria.exportar`      |      ✅       |        ✅         |   ✅    |      ❌       |
| `core.papelera.ver`            |      ✅       |        ✅         |   ✅    |      ❌       |
| `core.papelera.restaurar`      |      ✅       |        ✅         |   ❌    |      ❌       |
| `core.papelera.purgar`         |      ✅       |        ❌         |   ❌    |      ❌       |

## Permisos Implícitos (No Requieren Asignación)

Los siguientes permisos están disponibles para todos los usuarios autenticados, sin necesidad de asignación explícita:

| Permiso Implícito              | Descripción                           |
| ------------------------------ | ------------------------------------- |
| `core.auth.cambiar_password`   | Cambiar su propia contraseña.         |
| `core.auth.recuperar_password` | Solicitar recuperación de contraseña. |
| `core.auth.ver_perfil`         | Ver su propio perfil.                 |
| `core.auth.cerrar_sesion`      | Cerrar su propia sesión.              |

Estos permisos están hardcodeados en el middleware de autorización y no aparecen en la matriz de roles.

## Sincronización Tripartita

### 1. Seed Inicial (`prisma/seed.ts`)

\`\`\`typescript
export const PERMISOS = [
// ... todos los permisos del Core ...
] as const;

export const ROLES = [
{
clave: "ADMIN_SISTEMA",
nombre: "Administrador del Sistema",
nombreEn: "System Administrator",
permisos: "TODOS",
sistema: true,
},
{
clave: "ADMIN_OPERACIONES",
nombre: "Administrador de Operaciones",
nombreEn: "Operations Administrator",
permisos: [
"core.usuarios.ver",
"core.usuarios.gestionar",
// ... etc.
],
sistema: true,
},
// ... otros roles ...
];
\`\`\`

### 2. Catálogo Frontend (`src/modulos/autenticacion/permisos.ts`)

\`\`\`typescript
export const PERMISOS_AGRUPADOS = [
{
grupoEs: "Usuarios",
grupoEn: "Users",
permisos: [
{ clave: "core.usuarios.ver", es: "Ver listado de usuarios", en: "View user list" },
{ clave: "core.usuarios.gestionar", es: "Gestionar usuarios", en: "Manage users" },
// ... etc.
],
},
// ... otros grupos ...
];
\`\`\`

### 3. Migración Puntual (`scripts/permisos-core-v1.ts`)

Para bases de datos existentes que se actualicen a CIG ONE v1.0.0:

\`\`\`typescript
const ASIGNACIONES = [
{ permiso: "core.usuarios.ver", roles: ["ADMIN_SISTEMA", "ADMIN_OPERACIONES", "AUDITOR"] },
{ permiso: "core.usuarios.gestionar", roles: ["ADMIN_SISTEMA", "ADMIN_OPERACIONES"] },
// ... etc.
];
\`\`\`

## Reglas de Gestión

### Regla 1: No auto-eliminación

Un usuario NO puede:

- Desactivarse a sí mismo.
- Eliminarse a sí mismo.
- Cambiar su propio rol.
- Revocarse sus propios permisos.

**Implementación**: Validación en `PATCH /api/usuarios/[id]` y `DELETE /api/usuarios/[id]`.

### Regla 2: Al menos un ADMIN_SISTEMA activo

El sistema NO permite:

- Desactivar al último usuario con rol `ADMIN_SISTEMA`.
- Eliminar al último usuario con rol `ADMIN_SISTEMA`.
- Cambiar el rol del último usuario con rol `ADMIN_SISTEMA`.

**Implementación**: Validación en `PATCH /api/usuarios/[id]` y `DELETE /api/usuarios/[id]`.

### Regla 3: Roles de sistema no eliminables

Los roles con `sistema = true` NO pueden eliminarse desde la UI.

**Implementación**: Validación en `DELETE /api/roles/[id]`.

### Regla 4: Permisos huérfanos

Al desinstalar un módulo, el sistema debe:

1. Eliminar los permisos del módulo de todos los roles.
2. Registrar la acción en `EventoAuditoria`.

**Implementación**: Lógica en `POST /api/modulos/[clave]/purgar`.

## Cumplimiento Normativo

- **NIST SP 800-53 AC-3**: Control de acceso granular.
- **NIST SP 800-53 AC-6**: Mínimo privilegio.
- **ISO/IEC 27001 A.8.15**: Control de acceso a la información.
- **OWASP ASVS 4.1**: Verificación de control de acceso.
