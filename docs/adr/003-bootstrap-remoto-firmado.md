# ADR-003: Configuración de Canales mediante Bootstrap Remoto Firmado

## Estado

**✅ Aceptado (2026-12-04)**

## Contexto

Las URLs de los repositorios de módulos y del servidor de licencias pueden cambiar por diversas razones:

- Migración de GitHub Releases a un CDN propio.
- Cambio de proveedor de hosting del servidor de licencias.
- Rotación de tokens de acceso (ej: tokens de GitHub).

Hardcodear estas URLs en el código del Core tiene dos problemas graves:

1. **Rigidez operativa**: Cada cambio de URL requiere desplegar una nueva versión del Core, lo cual es costoso y lento.
2. **Riesgo de seguridad**: Si un atacante compromete el repositorio de código, podría cambiar las URLs a servidores maliciosos sin que el cliente lo note.

## Decisión

Implementar un mecanismo de **Bootstrap Remoto** con las siguientes características:

### Flujo de Bootstrap

1. **URL de bootstrap hardcoded**: El Core tiene una URL de bootstrap hardcoded (o en variable de entorno) que apunta al servidor de configuración del proveedor (ej: `https://config.cig-one.com/bootstrap`).

2. **Solicitud de configuración**: Al iniciar, el Core consulta esta URL con un `GET /bootstrap?fingerprint=`.

3. **Respuesta firmada**: El servidor responde con un JSON que contiene:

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
     "timestamp": 1733270400,
     "firma": "eyJhbGciOiJFUzI1NiIs..."
   }
   ```

4. **Validación de firma**: El Core valida la firma con una clave pública embebida (ECDSA P-256). Si la validación falla, el sistema entra en estado Fail-Fast y no arranca.

5. **Cache local**: La configuración se almacena en la tabla `Configuracion` con clave `BOOTSTRAP_CONFIG`. Si el servidor de bootstrap no responde en arranques posteriores, el Core usa la configuración en caché (siempre que no haya expirado, ej: 7 días).

### Rotación de Claves

- El servidor de configuración puede rotar su par de claves (pública/privada).
- El Core debe aceptar firmas de la clave pública anterior durante un período de transición (ej: 30 días).
- Esto se logra almacenando múltiples claves públicas en el Core (una actual, una anterior).

## Consecuencias

### Positivas

- **Flexibilidad operativa**: El proveedor puede cambiar URLs y tokens en tiempo real sin desplegar nuevo software.
- **Seguridad mejorada**: La firma criptográfica previene ataques Man-in-the-Middle (MitM) que inyecten URLs maliciosas.
- **Auditoría**: Cada solicitud de bootstrap queda registrada en `EventoAuditoria`.

### Negativas

- **Dependencia inicial**: El primer arranque del Core requiere conectividad al servidor de bootstrap.
- **Complejidad adicional**: Requiere implementación de firma y validación criptográfica.

## Riesgos

### Compromiso del servidor de bootstrap

Si un atacante compromete el servidor de configuración, podría inyectar URLs maliciosas.

**Mitigación:** El servidor de bootstrap debe estar protegido con las mismas medidas de seguridad que el servidor de licencias (TLS, WAF, monitoreo).

### Expiración de caché

Si el servidor de bootstrap está caído por más de 7 días, el Core no puede arrancar.

**Mitigación:** El proveedor debe garantizar un SLA de disponibilidad del servidor de bootstrap (ej: 99.99%).

## Cumplimiento Normativo

- **OWASP ASVS 8.3**: Verificación de la integridad de las actualizaciones y configuraciones remotas.
- **NIST SP 800-53 SI-7**: Protección de la integridad del software y la información.
- **ISO/IEC 27001 A.8.28**: Uso seguro de criptografía (firma digital de configuraciones).

## Alternativas Consideradas y Rechazadas

1. **URLs hardcodeadas en el código**: Rechazado por rigidez operativa y riesgo de seguridad.
2. **URLs en variables de entorno**: Rechazado porque requiere acceso al servidor del cliente para cambiarlas, lo cual es lento y costoso.
3. **Bootstrap sin firma criptográfica**: Rechazado porque es vulnerable a ataques MitM.
