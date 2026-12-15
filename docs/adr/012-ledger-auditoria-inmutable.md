# ADR-012: Ledger de Auditoría Inmutable (EventoAuditoria)

## Estado

**✅ Aceptado (2026-12-04)**

## Contexto

CIG ONE requiere un sistema de auditoría que registre todos los eventos significativos del sistema:

- Intentos de login (exitosos y fallidos).
- Cambios de contraseña.
- Activación de licencias.
- Descarga e instalación de módulos.
- Creación, modificación y eliminación de entidades críticas.

Este registro debe ser:

- **Inmutable**: No puede modificarse ni eliminarse una vez registrado.
- **Completo**: Debe capturar todos los eventos relevantes.
- **Consultable**: Debe permitir búsquedas por tipo de evento, usuario, fecha, etc.

## Decisión

Implementar un **ledger de auditoría inmutable** con las siguientes características:

### Modelo de Datos

- Tabla `EventoAuditoria` con campos:
  - `tipo`: Tipo de evento (ej: `LOGIN_EXITOSO`, `MODULO_DESCARGADO`).
  - `descripcion`: Descripción legible del evento.
  - `datos`: JSON con detalles específicos (ej: IP de origen, módulos descargados).
  - `usuarioId`, `usuarioNombre`: Referencia suave + snapshot del usuario que realizó la acción.
  - `ipOrigen`: IP desde la cual se realizó la acción.
  - `createdAt`: Timestamp del evento.

### Inmutabilidad

- La tabla `EventoAuditoria` no tiene operaciones `UPDATE` ni `DELETE` a nivel de aplicación.
- Solo se permiten operaciones `INSERT`.
- A nivel de base de datos, se puede implementar un trigger que prevenga `UPDATE` y `DELETE` (opcional).

### Consultas

- Se proporcionan endpoints API para consultar el ledger (solo para roles con permiso `core.auditoria.ver`).
- Las consultas permiten filtrar por tipo de evento, usuario, rango de fechas, etc.

## Consecuencias

### Positivas

- **Trazabilidad completa**: Todos los eventos significativos quedan registrados.
- **Cumplimiento normativo**: Satisface requisitos de ISO 27001, NIST 800-53 y otros estándares.
- **Detección de anomalías**: Permite identificar patrones sospechosos (ej: múltiples intentos de login fallidos).

### Negativas

- **Crecimiento de la base de datos**: La tabla `EventoAuditoria` puede crecer rápidamente.
  - **Mitigación**: Implementar una política de retención (ej: mantener eventos de los últimos 2 años, archivar eventos más antiguos).

### Riesgos

- **Exposición de información sensible**: Si el ledger contiene datos sensibles (ej: contraseñas en texto plano), puede ser un riesgo de seguridad.
  - **Mitigación**: Nunca registrar datos sensibles en el ledger. Solo registrar metadatos (ej: "contraseña cambiada", no la contraseña en sí).

## Cumplimiento Normativo

- **ISO/IEC 27001 A.8.29**: Registro de eventos de seguridad.
- **NIST SP 800-53 AU-2**: Registro de eventos auditables.
- **OWASP ASVS 7.1**: Registro de auditoría de eventos de seguridad.

## Alternativas Consideradas y Rechazadas

1. **Logs en archivos de texto**: Rechazado porque no son consultables fácilmente y no garantizan inmutabilidad.
2. **Sistemas de auditoría externos (ej: ELK Stack)**: Rechazado por complejidad operativa y dependencia de infraestructura adicional.
3. **Auditoría solo en entidades críticas**: Rechazado porque no proporciona trazabilidad completa del sistema.
