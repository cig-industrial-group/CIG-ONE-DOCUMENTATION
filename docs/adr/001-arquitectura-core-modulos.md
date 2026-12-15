# ADR-001: Arquitectura Core + Módulos Descargables

## Estado

**✅ Aceptado (2026-12-04)**

## Contexto

CIG ONE debe distribuirse bajo un modelo on-premise donde cada cliente instala el sistema en su propia infraestructura (servidor dedicado o nube privada). El modelo de negocio requiere:

1. **Licenciamiento granular por módulos**: El cliente adquiere solo los módulos que necesita (Manufacturing, IQC, Supply, etc.).
2. **Control del proveedor sin acceso a datos**: CIG (el proveedor) debe poder validar licencias y distribuir actualizaciones, pero NO debe tener acceso a los datos operativos del cliente.
3. **Independencia operativa**: Cada cliente opera de forma autónoma, sin dependencia de conectividad constante con el proveedor.
4. **Escalabilidad del ecosistema**: Nuevos módulos deben poder incorporarse sin modificar el Core.

## Decisión

Adoptar una arquitectura de **Core + Módulos Descargables** con las siguientes características:

### 1. Core (Cascarón Base)

El Core es un sistema mínimo que contiene exclusivamente:

- **Autenticación y gestión de usuarios**: Login, logout, recuperación de contraseña, gestión de roles y permisos.
- **Validación de licencias**: Activación, validación periódica, grace period.
- **Bootstrap remoto**: Obtención de URLs de configuración desde un servidor central firmado criptográficamente.
- **Sistema de descarga de módulos**: Descarga desde GitHub Releases (u otro canal configurable), validación de integridad (SHA-256 + firma), instalación en directorio aislado.
- **Cargador dinámico de módulos**: Descubrimiento de módulos instalados, registro de rutas y componentes en la UI.
- **Configuración global**: Parámetros del sistema que afectan a todos los módulos.

### 2. Módulos Independientes

Cada módulo funcional (Manufacturing, IQC, Supply, Engineering, Maintenance, etc.) es:

- Un **repositorio independiente** con su propio ciclo de versionado.
- Un **paquete descargable** que se instala en `modulos-activos/<modulo>/`.
- **Autónomo**: No depende de otros módulos para funcionar (aunque puede integrarse con ellos mediante APIs estables).
- **Declarativo**: Expone un manifiesto (`manifiesto.json`) que declara sus rutas, componentes, permisos y dependencias.

### 3. Comunicación Core ↔ Módulos

- El Core expone un **contexto de seguridad** (usuario autenticado, permisos, configuración).
- Los módulos consumen este contexto y registran sus rutas/componentes dinámicamente.
- La integración entre módulos se realiza mediante **eventos de dominio** (para operaciones asíncronas) o **APIs versionadas** (para operaciones síncronas).

## Consecuencias

### Positivas

- **Aislamiento de fallos**: Un módulo defectuoso no afecta al Core ni a otros módulos.
- **Actualizaciones independientes**: Cada módulo puede actualizarse sin redeployar el Core.
- **Licenciamiento granular real**: El cliente solo descarga e instala los módulos que ha licenciado.
- **Superficie de ataque reducida**: El Core es mínimo y auditable; los módulos pueden auditarse independientemente.
- **Escalabilidad del ecosistema**: Nuevos módulos se agregan sin modificar el Core.

### Negativas

- **Complejidad inicial**: El sistema de descarga, validación criptográfica y cargador dinámico añade complejidad al Core.
- **Dependencia de infraestructura de distribución**: Requiere un repositorio (GitHub Releases, CDN, etc.) para distribuir módulos.
- **Gestión de versiones**: Debe mantenerse una matriz de compatibilidad entre versiones del Core y módulos.

### Riesgos

- **Compromiso del canal de distribución**: Si un atacante compromete el repositorio de módulos, podría distribuir módulos maliciosos.
  - **Mitigación**: Validación estricta de hash SHA-256 + firma criptográfica (ECDSA P-256) de cada paquete.
- **Incompatibilidad de versiones**: Un módulo nuevo podría no ser compatible con una versión antigua del Core.
  - **Mitigación**: El manifiesto del módulo declara la versión mínima del Core requerida; el Core valida antes de instalar.

## Cumplimiento Normativo

- **ISO/IEC 27001 A.8.15**: Integridad de software impuesta por validación criptográfica de módulos descargados.
- **NIST SP 800-53 CM-5**: Control de acceso a la descarga de software (solo módulos licenciados pueden descargarse).
- **OWASP ASVS 5.3**: Protección de la cadena de suministro de software (validación de integridad y autenticidad).

## Alternativas Consideradas y Rechazadas

1. **Monolito con feature flags**: Rechazado porque no permite aislamiento físico de módulos ni distribución independiente.
2. **Microservicios completos**: Rechazado porque añade complejidad operativa innecesaria para el modelo on-premise (orquestación, red, despliegue).
3. **Multi-tenancy SaaS**: Rechazado porque viola el requisito de que el proveedor NO acceda a datos de clientes.
