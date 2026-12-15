# ESPEC-002: Contratos de APIs del Core

**Archivo:** `docs/especificaciones/espec-002-apis-core.md`

## Propósito

Definir los contratos completos de todos los endpoints del Core de CIG ONE, incluyendo:

- Rutas HTTP.
- Métodos permitidos.
- Payloads de request y response.
- Códigos de estado HTTP.
- Códigos de error estables.
- Validaciones de entrada.
- Permisos requeridos.

## Principios de Diseño

1. **Fail-Fast:** Validar entrada antes de procesar.
2. **Códigos de error estables:** El frontend puede depender de códigos como `USUARIO_NO_EXISTE`.
3. **Guardia de permisos:** Toda ruta protegida invoca `requerirPermiso()` en la primera línea.
4. **Respuestas consistentes:** Éxito retorna el recurso, error retorna `{ error: "CODIGO" }`.
5. **Validación estricta:** Rechazar entradas malformadas con `400 Bad Request`.

## Convenciones Globales

### Códigos de Estado HTTP

| Código                      | Significado         | Uso                        |
| --------------------------- | ------------------- | -------------------------- |
| `200 OK`                    | Éxito               | GET, PATCH, PUT            |
| `201 Created`               | Recurso creado      | POST                       |
| `204 No Content`            | Éxito sin contenido | DELETE                     |
| `400 Bad Request`           | Entrada inválida    | Validación fallida         |
| `401 Unauthorized`          | No autenticado      | JWT inválido o expirado    |
| `403 Forbidden`             | No autorizado       | Permiso insuficiente       |
| `404 Not Found`             | Recurso no existe   | ID inválido                |
| `409 Conflict`              | Conflicto           | Duplicado, estado inválido |
| `429 Too Many Requests`     | Rate limit excedido | Fuerza bruta               |
| `500 Internal Server Error` | Error interno       | Bug, excepción no manejada |

### Formato de Respuesta de Error

```json
{
  "error": "CODIGO_ESTABLE",
  "mensaje": "Descripción legible del error (opcional, solo en desarrollo)"
}
```

## Autenticación

Todas las rutas protegidas requieren cookie `session` con JWT válido.

- El JWT se valida en el middleware `src/middleware.ts`.
- Si el JWT es inválido, se retorna `401 Unauthorized` con `{ error: "NO_AUTENTICADO" }`.

### API: Autenticación

#### POST `/api/auth/login`

**Propósito:** Autenticar usuario y crear sesión.

**Request:**

```json
{
  "correo": "admin@cig.local",
  "password": "MiPassword123!"
}
```

**Validaciones:**

- `correo`: String no vacío, formato email válido.
- `password`: String no vacío, longitud mínima 1.

**Response (200 OK):**

```json
{
  "usuario": {
    "id": "cuid123",
    "nombre": "Administrador",
    "correo": "admin@cig.local",
    "rol": {
      "clave": "ADMIN_SISTEMA",
      "nombre": "Administrador del Sistema"
    },
    "debeCambiarPassword": false,
    "permisos": ["core.usuarios.ver", "core.usuarios.gestionar", "..."]
  }
}
```

**Set-Cookie:**

```text
session=<JWT>; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=86400
```

**Errores:**

| Código                   | HTTP | Descripción                   |
| ------------------------ | ---- | ----------------------------- |
| `CREDENCIALES_INVALIDAS` | 401  | Correo o password incorrectos |
| `USUARIO_INACTIVO`       | 403  | Usuario desactivado           |
| `USUARIO_BLOQUEADO`      | 429  | Demasiados intentos fallidos  |
| `VALIDACION_FALLIDA`     | 400  | Entrada malformada            |

**Auditoría:**

- Éxito: `LOGIN_EXITOSO` con IP de origen.
- Fallo: `LOGIN_FALLIDO` con correo intentado e IP.

**Rate Limiting:**

- Máximo 5 intentos por IP en 15 minutos.
- Máximo 10 intentos por correo en 1 hora.

#### POST `/api/auth/logout`

**Propósito:** Cerrar sesión y eliminar cookie.

**Request:** Vacío.

**Response (200 OK):**

```json
{
  "ok": true
}
```

**Set-Cookie:**

```text
session=; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=0
```

**Auditoría:** `LOGOUT_EXITOSO`.

#### POST `/api/auth/cambiar-password`

**Propósito:** Cambiar contraseña del usuario autenticado.

**Request:**

```json
{
  "passwordActual": "MiPassword123!",
  "passwordNueva": "NuevoPassword456!"
}
```

**Validaciones:**

- `passwordActual`: String no vacío.
- `passwordNueva`: String, longitud mínima 12, debe contener mayúsculas, minúsculas, números y símbolos.
- `passwordNueva` ≠ `passwordActual`.

**Response (200 OK):**

```json
{
  "ok": true,
  "mensaje": "Contraseña cambiada exitosamente"
}
```

**Efectos:**

- Actualiza `passwordHash` con Argon2id.
- Actualiza `passwordCambiadaEn = now()` (revoca sesiones anteriores).
- Si `debeCambiarPassword = true`, lo establece en `false`.
- Elimina archivo `DATA_DIR/credenciales-iniciales.txt` si existe.

**Errores:**

| Código                     | HTTP | Descripción                         |
| -------------------------- | ---- | ----------------------------------- |
| `PASSWORD_ACTUAL_INVALIDO` | 400  | Password actual incorrecto          |
| `PASSWORD_DEBIL`           | 400  | Password nueva no cumple políticas  |
| `PASSWORD_IGUAL`           | 400  | Password nueva es igual a la actual |
| `VALIDACION_FALLIDA`       | 400  | Entrada malformada                  |

**Auditoría:** `PASSWORD_CAMBIADO`.

#### POST `/api/auth/recuperar-password/solicitar`

**Propósito:** Solicitar código de recuperación de contraseña.

**Request:**

```json
{
  "correo": "admin@cig.local"
}
```

**Response (200 OK):**

```json
{
  "ok": true,
  "mensaje": "Si el correo existe, se ha enviado un código de recuperación"
}
```

**Nota:** Siempre retorna 200 para no revelar si el correo existe (prevención de enumeración de usuarios).

**Efectos:**

Si el correo existe y el usuario está activo:

1. Genera código aleatorio de 6 dígitos.
2. Hash del código con Argon2id.
3. Crea registro en tabla `Restablecimiento` con `expiraEn = now() + 15 minutos`.
4. Envía correo con código (si SMTP configurado) o lo muestra en consola (modo desarrollo).

**Auditoría:** `RECUPERACION_SOLICITADA`.

#### POST `/api/auth/recuperar-password/verificar`

**Propósito:** Verificar código y establecer nueva contraseña.

**Request:**

```json
{
  "correo": "admin@cig.local",
  "codigo": "123456",
  "passwordNueva": "NuevoPassword456!"
}
```

**Validaciones:**

- `codigo`: String, exactamente 6 dígitos.
- `passwordNueva`: Mismas políticas que cambiar-password.

**Response (200 OK):**

```json
{
  "ok": true,
  "mensaje": "Contraseña restablecida exitosamente"
}
```

**Efectos:**

1. Verifica que exista un registro en `Restablecimiento` para el correo.
2. Verifica que el código no haya expirado (`expiraEn > now()`).
3. Verifica que el hash del código coincida con `codigoHash`.
4. Actualiza `passwordHash` del usuario.
5. Actualiza `passwordCambiadaEn = now()`.
6. Marca el registro en `Restablecimiento` como `usadoEn = now()`.

**Errores:**

| Código              | HTTP | Descripción                  |
| ------------------- | ---- | ---------------------------- |
| `CODIGO_INVALIDO`   | 400  | Código incorrecto            |
| `CODIGO_EXPIRADO`   | 400  | Código expirado (>15 min)    |
| `USUARIO_NO_EXISTE` | 404  | Correo no existe             |
| `PASSWORD_DEBIL`    | 400  | Password no cumple políticas |

**Auditoría:** `PASSWORD_RESTABLECIDO`.

## API: Usuarios

### GET `/api/usuarios`

**Propósito:** Listar usuarios (con filtro opcional de activos/inactivos).

**Query Params:**

- `incluirInactivos`: `true` | `false` (default: `false`).

**Permisos requeridos:** `core.usuarios.ver`

**Response (200 OK):**

```json
[
  {
    "id": "cuid123",
    "nombre": "Administrador",
    "correo": "admin@cig.local",
    "rol": {
      "id": "rol123",
      "clave": "ADMIN_SISTEMA",
      "nombre": "Administrador del Sistema"
    },
    "activo": true,
    "ultimoAcceso": "2026-12-04T10:30:00Z",
    "createdAt": "2026-12-01T08:00:00Z"
  }
]
```

### POST `/api/usuarios`

**Propósito:** Crear nuevo usuario.

**Request:**

```json
{
  "nombre": "Juan Pérez",
  "correo": "juan@cig.local",
  "password": "Password123!",
  "rolId": "rol123"
}
```

**Validaciones:**

- `nombre`: String no vacío, longitud 2-100.
- `correo`: String, formato email válido, longitud máxima 255.
- `password`: String, longitud mínima 12, cumple políticas de complejidad.
- `rolId`: String, debe existir en tabla `Rol`.

**Permisos requeridos:** `core.usuarios.gestionar`

**Response (201 Created):**

```json
{
  "id": "cuid456",
  "nombre": "Juan Pérez",
  "correo": "juan@cig.local",
  "rol": {
    "id": "rol123",
    "clave": "OPERADOR_ALMACEN",
    "nombre": "Operador de Almacén"
  },
  "activo": true,
  "debeCambiarPassword": true,
  "createdAt": "2026-12-04T10:30:00Z"
}
```

**Efectos:**

- Crea usuario con `debeCambiarPassword = true`.
- Hash de password con Argon2id.

**Errores:**

| Código               | HTTP | Descripción                      |
| -------------------- | ---- | -------------------------------- |
| `CORREO_DUPLICADO`   | 409  | Ya existe usuario con ese correo |
| `ROL_NO_EXISTE`      | 404  | `rolId` no existe                |
| `PASSWORD_DEBIL`     | 400  | Password no cumple políticas     |
| `VALIDACION_FALLIDA` | 400  | Entrada malformada               |

**Auditoría:** `USUARIO_CREADO` con datos del nuevo usuario.

### PATCH `/api/usuarios/[id]`

**Propósito:** Actualizar usuario (nombre, correo, rol, activo).

**Request (todos los campos son opcionales):**

```json
{
  "nombre": "Juan Carlos Pérez",
  "rolId": "rol456",
  "activo": false
}
```

**Permisos requeridos:** `core.usuarios.gestionar`

**Response (200 OK):**

```json
{
  "id": "cuid456",
  "nombre": "Juan Carlos Pérez",
  "correo": "juan@cig.local",
  "rol": {
    "id": "rol456",
    "clave": "INSPECTOR_CALIDAD",
    "nombre": "Inspector de Calidad"
  },
  "activo": false,
  "updatedAt": "2026-12-04T11:00:00Z"
}
```

**Errores:**

| Código                             | HTTP | Descripción                             |
| ---------------------------------- | ---- | --------------------------------------- |
| `USUARIO_NO_EXISTE`                | 404  | ID no existe                            |
| `CORREO_DUPLICADO`                 | 409  | Nuevo correo ya existe                  |
| `ROL_NO_EXISTE`                    | 404  | Nuevo `rolId` no existe                 |
| `NO_PUEDE_DESACTIVARSE_A_SI_MISMO` | 400  | Usuario intenta desactivarse a sí mismo |

**Auditoría:** `USUARIO_MODIFICADO` con campos modificados.

### DELETE `/api/usuarios/[id]`

**Propósito:** Enviar usuario a papelera (Nivel 2).

**Permisos requeridos:** `core.usuarios.gestionar`

**Response (200 OK):**

```json
{
  "ok": true,
  "restaurableDuranteDias": 30
}
```

**Efectos:**

- Crea registro en `Papelera` con snapshot completo del usuario.
- Elimina usuario de tabla `Usuario`.

**Errores:**

| Código                            | HTTP | Descripción                                   |
| --------------------------------- | ---- | --------------------------------------------- |
| `USUARIO_NO_EXISTE`               | 404  | ID no existe                                  |
| `NO_PUEDE_ELIMINAR_A_SI_MISMO`    | 400  | Usuario intenta eliminarse a sí mismo         |
| `NO_PUEDE_ELIMINAR_ADMIN_SISTEMA` | 400  | Intento de eliminar el último `ADMIN_SISTEMA` |

**Auditoría:** `USUARIO_ELIMINADO`.

## API: Licencias

### POST `/api/licencias/activar`

**Propósito:** Activar licencia mediante clave.

**Request:**

```json
{
  "clave": "LIC-2026-ABC123-XYZ789"
}
```

**Validaciones:**

- `clave`: String, formato `LIC-<AÑO>-<ALFANUMÉRICO>`.

**Response (200 OK):**

```json
{
  "ok": true,
  "licencia": {
    "clave": "LIC-2026-ABC123-XYZ789",
    "empresa": "Acme Manufacturing S.A. de C.V.",
    "tipo": "SUSCRIPCION",
    "modulos": ["manufacturing", "iqc"],
    "fechaInicio": "2026-12-04T00:00:00Z",
    "fechaExpiracion": "2027-12-04T00:00:00Z",
    "estado": "ACTIVA"
  },
  "modulosAutorizados": [
    {
      "clave": "manufacturing",
      "nombre": "Manufacturing",
      "version": "1.0.0",
      "urlDescarga": "https://github.com/cig-one/modulo-manufacturing/releases/download/v1.0.0/manufacturing-1.0.0.tar.gz",
      "hashEsperado": "sha256:a1b2c3d4e5f6..."
    },
    {
      "clave": "iqc",
      "nombre": "IQC",
      "version": "1.0.0",
      "urlDescarga": "https://github.com/cig-one/modulo-iqc/releases/download/v1.0.0/iqc-1.0.0.tar.gz",
      "hashEsperado": "sha256:f6e5d4c3b2a1..."
    }
  ]
}
```

**Efectos:**

1. Core envía POST al servidor de licencias (`activacionUrl` del bootstrap) con:

```json
{
  "clave": "LIC-2026-ABC123-XYZ789",
  "fingerprint": "sha256:..."
}
```

2. Servidor valida clave y fingerprint.
3. Servidor retorna JWT firmado con claims de licencia.
4. Core guarda JWT en tabla `Licencia`.
5. Core retorna lista de módulos autorizados con URLs de descarga.

**Errores:**

| Código                             | HTTP | Descripción                           |
| ---------------------------------- | ---- | ------------------------------------- |
| `LICENCIA_INVALIDA`                | 400  | Clave no existe o está malformada     |
| `LICENCIA_EXPIRADA`                | 403  | Licencia expirada                     |
| `LICENCIA_REVOCADA`                | 403  | Licencia revocada por el proveedor    |
| `FINGERPRINT_INVALIDO`             | 403  | Licencia ya activada en otro servidor |
| `SERVIDOR_LICENCIAS_NO_DISPONIBLE` | 503  | Servidor de licencias no responde     |

**Auditoría:** `LICENCIA_ACTIVADA`.

### POST `/api/licencias/validar`

**Propósito:** Validar licencia periódicamente (cada 24h).

**Request:** Vacío (usa licencia en caché).

**Response (200 OK):**

```json
{
  "ok": true,
  "estado": "VALIDA",
  "modulos": ["manufacturing", "iqc"],
  "proximaValidacion": "2026-12-05T10:30:00Z"
}
```

**Efectos:**

Core envía POST al servidor de licencias (`validacionUrl` del bootstrap).

El servidor valida y retorna nuevo JWT firmado (o código de revocación).

Core actualiza `ultimaValidacion` y `ultimaValidacionExitosa`.

**Lógica de Grace Period:**

| Condición                                                                      | Estado              |
| ------------------------------------------------------------------------------ | ------------------- |
| Servidor responde con éxito                                                    | `VALIDA`            |
| Servidor no responde y han pasado menos de 72h desde última validación exitosa | `GRACE_PERIOD`      |
| Servidor no responde y han pasado 72h o más                                    | `MODO_SOLO_LECTURA` |
| Servidor responde con revocación                                               | `REVOCADA`          |

**Errores:**

| Código                 | HTTP | Descripción              |
| ---------------------- | ---- | ------------------------ |
| `LICENCIA_NO_ACTIVADA` | 400  | No hay licencia activada |
| `LICENCIA_REVOCADA`    | 403  | Licencia revocada        |

**Auditoría:**

- Éxito: `LICENCIA_VALIDADA`.
- Fallo: `LICENCIA_VALIDACION_FALLIDA`.

## API: Módulos

### GET `/api/modulos/disponibles`

**Propósito:** Listar módulos disponibles en el repositorio (según licencia).

**Permisos requeridos:** `core.modulos.ver`

**Response (200 OK):**

```json
[
  {
    "clave": "manufacturing",
    "nombre": "Manufacturing",
    "versionDisponible": "1.2.0",
    "versionInstalada": "1.0.0",
    "instalado": true,
    "actualizable": true,
    "urlDescarga": "https://github.com/cig-one/modulo-manufacturing/releases/download/v1.2.0/manufacturing-1.2.0.tar.gz",
    "hashEsperado": "sha256:..."
  },
  {
    "clave": "iqc",
    "nombre": "IQC",
    "versionDisponible": "1.0.0",
    "versionInstalada": null,
    "instalado": false,
    "actualizable": false,
    "urlDescarga": "https://github.com/cig-one/modulo-iqc/releases/download/v1.0.0/iqc-1.0.0.tar.gz",
    "hashEsperado": "sha256:..."
  }
]
```

### POST `/api/modulos/descargar`

**Propósito:** Descargar e instalar un módulo.

**Request:**

```json
{
  "clave": "manufacturing"
}
```

**Permisos requeridos:** `core.modulos.gestionar`

**Response (200 OK):**

```json
{
  "ok": true,
  "modulo": {
    "clave": "manufacturing",
    "nombre": "Manufacturing",
    "version": "1.2.0",
    "rutaInstalacion": "modulos-activos/manufacturing",
    "hashIntegridad": "sha256:a1b2c3d4e5f6...",
    "firmaValida": true
  }
}
```

**Efectos:**

1. Descarga paquete desde `urlDescarga`.
2. Calcula SHA-256 del paquete descargado.
3. Compara con `hashEsperado` de la licencia.
4. Si no coincide, rechaza instalación.
5. Extrae paquete en `modulos-activos/<clave>/`.
6. Valida firma criptográfica del manifiesto.
7. Crea/actualiza registro en `ModuloInstalado`.

**Errores:**

| Código                 | HTTP | Descripción                                    |
| ---------------------- | ---- | ---------------------------------------------- |
| `MODULO_NO_AUTORIZADO` | 403  | Módulo no está en la licencia                  |
| `HASH_INVALIDO`        | 400  | Hash del paquete no coincide con el esperado   |
| `FIRMA_INVALIDA`       | 400  | Firma criptográfica del manifiesto es inválida |
| `MODULO_YA_INSTALADO`  | 409  | Módulo ya está instalado (usar `/actualizar`)  |
| `DESCARGA_FALLIDA`     | 500  | Error al descargar el paquete                  |

**Auditoría:** `MODULO_DESCARGADO`.

### POST `/api/modulos/[clave]/actualizar`

**Propósito:** Actualizar módulo instalado a nueva versión.

**Request:** Vacío (usa versión disponible en repositorio).

**Permisos requeridos:** `core.modulos.gestionar`

**Response (200 OK):**

```json
{
  "ok": true,
  "modulo": {
    "clave": "manufacturing",
    "version": "1.2.0",
    "versionAnterior": "1.0.0"
  }
}
```

**Efectos:**

1. Descarga nueva versión.
2. Valida hash y firma.
3. Reemplaza directorio `modulos-activos/<clave>/`.
4. Actualiza registro en `ModuloInstalado`.

**Auditoría:** `MODULO_ACTUALIZADO`.

### POST `/api/modulos/[clave]/desactivar`

**Propósito:** Desactivar módulo (no lo elimina, solo lo oculta de la UI).

**Permisos requeridos:** `core.modulos.gestionar`

**Response (200 OK):**

```json
{
  "ok": true
}
```

**Efectos:**

- Actualiza `ModuloInstalado.activo = false`.
- Módulo sigue instalado pero no aparece en la UI.

**Auditoría:** `MODULO_DESACTIVADO`.

## API: Configuración

### GET `/api/configuracion/bootstrap`

**Propósito:** Obtener configuración actual del bootstrap.

**Permisos requeridos:** `core.configuracion.ver`

**Response (200 OK):**

```json
{
  "licencias": {
    "validacionUrl": "https://lic.cig-one.com/validar",
    "activacionUrl": "https://lic.cig-one.com/activar"
  },
  "modulos": {
    "repositorioUrl": "https://api.github.com/repos/cig-one/modulos/releases",
    "tokenRepositorio": "ghp_..."
  },
  "ultimaActualizacion": "2026-12-04T10:30:00Z"
}
```

### PATCH `/api/configuracion/bootstrap`

**Propósito:** Actualizar configuración del bootstrap (solo para `ADMIN_SISTEMA`).

**Request:**

```json
{
  "licencias": {
    "validacionUrl": "https://lic.nuevo-servidor.com/validar"
  }
}
```

**Permisos requeridos:** `core.configuracion.gestionar`

**Response (200 OK):**

```json
{
  "ok": true
}
```

**Auditoría:** `CONFIGURACION_ACTUALIZADA`.

## API: Auditoría

### GET `/api/auditoria`

**Propósito:** Consultar ledger de auditoría.

**Query Params:**

- `tipo`: Filtrar por tipo de evento (opcional).
- `usuarioId`: Filtrar por usuario (opcional).
- `desde`: Fecha inicio (ISO 8601, opcional).
- `hasta`: Fecha fin (ISO 8601, opcional).
- `pagina`: Número de página (default: 1).
- `porPagina`: Resultados por página (default: 50, máximo: 100).

**Permisos requeridos:** `core.auditoria.ver`

**Response (200 OK):**

```json
{
  "eventos": [
    {
      "id": "evt123",
      "tipo": "LOGIN_EXITOSO",
      "descripcion": "Inicio de sesión exitoso",
      "datos": {
        "ipOrigen": "192.168.1.100",
        "userAgent": "Mozilla/5.0..."
      },
      "usuarioId": "usr123",
      "usuarioNombre": "Administrador",
      "ipOrigen": "192.168.1.100",
      "createdAt": "2026-12-04T10:30:00Z"
    }
  ],
  "total": 1234,
  "pagina": 1,
  "porPagina": 50,
  "totalPaginas": 25
}
```

## Cumplimiento Normativo

- **OWASP ASVS 4.1:** Control de acceso granular en cada endpoint.
- **OWASP ASVS 5.1:** Validación de entrada en toda frontera HTTP.
- **NIST SP 800-53 SI-10:** Validación e integridad de la información.
- **NIST SP 800-53 AU-2:** Registro de eventos auditables.
- **ISO/IEC 27001 A.8.15:** Integridad de datos impuesta por validaciones.
