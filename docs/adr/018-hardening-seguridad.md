# ADR-018: Hardening de Seguridad (Security Headers, Validación Zod, Rate Limiting y Redacción de PII)

## Estado
**🔄 Pendiente de Aprobación (2026-12-12)**

> ⚠️ Este ADR documenta la estrategia de hardening de seguridad correspondiente a la TAREA-015.
> Queda **pendiente de aprobación formal**; una vez aprobado, su estado cambiará a
> **✅ Aceptado** y las mitigaciones descritas pasarán a ser requisitos vinculantes del Core.

## Contexto
El Core de CIG ONE expone APIs HTTP en un entorno on-premise donde el servidor suele estar
detrás de un reverse proxy corporativo. Las especificaciones base (ESPEC-002, ESPEC-003,
ESPEC-008) definen contratos y control de acceso, pero no fijan una línea base unificada de
hardening a nivel de transporte, validación de entrada, limitación de abuso y protección de
datos personales en logs.

Requisitos identificados:

- **OWASP ASVS 4.1 / V14**: Configuración segura de headers HTTP (CSP, HSTS, X-Frame-Options).
- **OWASP ASVS 5.1**: Validación de todo input en el borde del sistema antes de la lógica de negocio.
- **NIST SP 800-53 SC-5**: Protección contra denegación de servicio (rate limiting).
- **NIST SP 800-53 AU-2 / ISO 27001 A.8.15**: Los registros no deben exponer PII ni secretos.
- **ADR-007**: Las sesiones viven en cookies httpOnly; el transporte debe reforzarse con HSTS/CSP.

**Problema a resolver**: Estandarizar una capa única de hardening, aplicable a todas las rutas
del Core y de los módulos, sin acoplar los módulos a implementaciones internas del Core.

## Decisión
Adoptar una **capa de hardening de cuatro pilares**, centralizada en `/src/core/security`:

### 1. Security Headers (middleware `security-headers.ts` + `next.config.ts`)
Todas las respuestas HTTP del Core incluyen:

| Header | Valor | Propósito |
|---|---|---|
| `Content-Security-Policy` | `default-src 'self'` + `connect-src` restringido a orígenes de bootstrap/licencia | Mitigar XSS e inyección |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains; preload` | Forzar HTTPS |
| `X-Frame-Options` | `DENY` | Prevenir clickjacking |
| `X-Content-Type-Options` | `nosniff` | Prevenir MIME sniffing |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Control de fuga de referencias |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=(), payment=()` | Deshabilitar APIs no usadas |

La CSP se construye desde configuración (no hardcodeada), consistente con la prohibición de
TAREA-001 de fijar URLs de bootstrap/licencia en el código fuente.

### 2. Validación de Entrada con Zod (`request-validator.ts` + `schemas/common.schemas.ts`)
- Todo endpoint valida su payload con un esquema Zod explícito **antes** de invocar la lógica de negocio.
- Los errores devuelven `400` con detalles tipados; nunca se propaga el objeto crudo del cliente.
- Los esquemas compartidos (`common.schemas.ts`) garantizan consistencia entre Core y módulos vía SDK.

### 3. Rate Limiting Distribuido (`rate-limiter.ts`, backend Redis)
- Contador por `(ip, ruta)` con ventanas deslizantes simples (`INCR` + `EXPIRE` atómico por clave).
- Límites diferenciados por sensibilidad de endpoint (ej: login mucho más estricto que lectura).
- Al superar el límite se responde `429 Too Many Requests`.
- Redis permite compartir el estado entre múltiples instancias detrás del balanceador.
- Fail-closed opcional: si Redis está indisponible, los endpoints críticos (auth) rechazan por defecto.

### 4. Redacción de PII en Logs (`pii-redactor.ts`)
- Toda escritura de log pasa por `redactPII()`:
  - Correos: se preserva el usuario local y se enmascara el dominio (`usuario@***`).
  - IPs: se conservan los dos primeros octetos (`192.168.*.*`).
  - Campos sensibles (`password`, `passwordHash`, `token`, `jwt`): reemplazo total por `***REDACTED***`.
- En producción, las respuestas de error **nunca** incluyen stack traces; solo códigos de error y mensajes seguros.

## Consecuencias

### Positivas
- **Defensa en profundidad**: Cuatro capas independientes; el fallo de una no derriba las demás.
- **Uniformidad**: Core y módulos comparten la misma línea base mediante middleware central.
- **Cumplimiento**: Satisface controles de OWASP ASVS, NIST SP 800-53 (SC-5, SI-10, AU-2) e ISO 27001 A.8.
- **Auditoria limpia**: El ledger de auditoría (ADR-012) deja de contaminarse con PII.

### Negativas
- **Dependencia de Redis**: Introduce un componente de infraestructura adicional.
  - **Mitigación**: Modo degradado fail-closed para rutas críticas; despliegue de Redis gestionado o embebido según contrato de servicio.
- **Falsos positivos de rate limiting** en NAT corporativos (muchos usuarios, una IP).
  - **Mitigación**: Encabezado `X-Forwarded-For` validado contra lista de proxies confiados; límites ajustables por instancia.
- **CSP restrictiva** puede romper recursos de terceros legítimos de un módulo.
  - **Mitigación**: Los módulos declaran sus orígenes requeridos en el manifiesto; el Core los fusiona al generar la CSP.

### Riesgos
- **Bypass por rutas no registradas**: Un endpoint nuevo que omita el middleware queda sin hardening.
  - **Mitigación**: El middleware se aplica globalmente en el borde de Next.js; pruebas E2E verifican headers en cada ruta publicada (TAREA-012).
- **Colisión/abuso de claves de rate limit** con IPs spoofeadas.
  - **Mitigación**: Solo se confía en `X-Forwarded-For` cuando la conexión proviene del proxy interno declarado.

## Cumplimiento Normativo

- **OWASP ASVS 4.1 / 5.1 / 6.4 / 14.1-14.3**: Control de acceso, validación de entrada, manejo de errores y configuración de headers HTTP.
- **NIST SP 800-53 SC-5**: Threat Protection and Response (rate limiting / anti-DoS).
- **NIST SP 800-53 SI-10**: Information Input Validation (Zod en el borde).
- **NIST SP 800-53 AU-2 / SI-11**: Generación de logs sin PII y manejo de errores sin información sensible.
- **ISO/IEC 27001:2022 A.8.9**: Gestión de vulnerabilidades y configuración segura.
- **ISO/IEC 27001:2022 A.8.15**: Logging protegido contra exposición de datos personales.
- **GDPR Art. 5(1)(c) / LFPDPPP**: Minimización de datos en registros.

## Alternativas Consideradas y Rechazadas

1. **Confiar solo en el reverse proxy para los headers de seguridad**:
   - **Rechazado** porque en despliegues on-premise el proxy lo configura el cliente (no controlable); el software debe asegurar su propia línea base (defense-in-depth).

2. **Rate limiting en memoria por proceso**:
   - **Rechazado** porque no funciona correctamente con múltiples instancias y se reinicia con cada deploy; Redis da estado compartido y persistente.

3. **Validación manual de inputs (if/else por campo)**:
   - **Rechazado** porque es propenso a omisiones y no genera contratos reutilizables; Zod provee esquemas tipados, composables y testeables.

4. **Máscara de PII solo en la capa de UI (no en logs)**:
   - **Rechazado** porque la filtración relevante ocurre en logs y ledger de auditoría, no en la interfaz.

5. **CSP con `'unsafe-eval'` y `'unsafe-inline'` permanentes**:
   - **Rechazado** como política fija: debilita críticamente la mitigación XSS. Si algún módulo los requiere, debe justificarse en su manifiesto y aprobarse explícitamente (esta es la razón principal por la que este ADR queda pendiente de aprobación: la CSP definitiva de la TAREA-015 contenía estas directivas y se endureció en esta decisión).

---
