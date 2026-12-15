# ADR-007: Sesiones JWT en Cookies httpOnly

## Estado

**✅ Aceptado (2026-12-04)**

## Contexto

CIG ONE requiere un sistema de autenticación seguro que:

- Prevenga ataques de Cross-Site Scripting (XSS) que roben tokens de sesión.
- Prevenga ataques de Cross-Site Request Forgery (CSRF).
- Permita revocación de sesiones (ej: al cambiar contraseña).
- Sea compatible con Server-Side Rendering (SSR) de Next.js.

## Decisión

Implementar **sesiones basadas en JWT almacenadas en cookies httpOnly** con las siguientes características:

### Estructura del JWT

- **Payload**: Contiene `usuarioId`, `rolId`, `permisos`, `iat` (issued at), `exp` (expiration).
- **Firma**: HMAC-SHA256 con una clave secreta (`AUTH_SECRET`) almacenada en variable de entorno.
- **Duración**: 24 horas (configurable).

### Almacenamiento en Cookie

- **httpOnly**: La cookie no es accesible desde JavaScript (previene robo por XSS).
- **Secure**: La cookie solo se envía sobre HTTPS (previene interceptación en redes inseguras).
- **SameSite=Strict**: La cookie solo se envía en solicitudes del mismo sitio (previene CSRF).
- **Path=/**: La cookie es válida para todas las rutas del sistema.

### Revocación de Sesiones

- Cada usuario tiene un campo `passwordCambiadaEn` en la base de datos.
- El middleware de autenticación verifica que el `iat` del JWT sea posterior a `passwordCambiadaEn`.
- Si el JWT es anterior, se considera revocado y se rechaza la solicitud.

## Consecuencias

### Positivas

- **Seguridad contra XSS**: Las cookies httpOnly no son accesibles desde JavaScript.
- **Seguridad contra CSRF**: SameSite=Strict previene solicitudes cross-site.
- **Compatibilidad con SSR**: Las cookies se envían automáticamente en solicitudes del servidor.

### Negativas

- **Estado en el servidor**: La revocación de sesiones requiere consultar la base de datos en cada solicitud.
  - **Mitigación**: El campo `passwordCambiadaEn` se cachea en memoria (con invalidación al cambiar contraseña).

### Riesgos

- **Robo de cookie**: Si un atacante obtiene la cookie (ej: por malware en el cliente), puede impersonar al usuario hasta que expire el JWT.
  - **Mitigación**: Duración corta del JWT (24h) y revocación inmediata al cambiar contraseña.

## Cumplimiento Normativo

- **OWASP ASVS 3.3.1**: Gestión segura de sesiones (httpOnly, Secure, SameSite).
- **NIST SP 800-63B §7.1**: Revocación de sesiones al cambiar credenciales.
- **ISO/IEC 27001 A.8.15**: Protección de credenciales de autenticación.

## Alternativas Consideradas y Rechazadas

1. **JWT en localStorage**: Rechazado porque es vulnerable a ataques XSS.
2. **Sesiones basadas en servidor (express-session)**: Rechazado porque no escala horizontalmente sin almacenamiento compartido y es incompatible con SSR de Next.js.
3. **JWT sin revocación**: Rechazado porque no permite invalidar sesiones al cambiar contraseña.
