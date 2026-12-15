# ADR-017: Estrategia Multi-Empresa (Aislamiento de Datos)

## Estado

**✅ Aceptado (2026-12-10)**

## Contexto

CIG ONE debe soportar múltiples empresas con aislamiento estricto de datos, considerando:

- **Modelo de negocio on-premise**: Cada cliente instala el sistema en su propia infraestructura (servidor dedicado o nube privada).
- **Grupos industriales con múltiples filiales**: Un mismo cliente puede operar varias empresas/plantas dentro de una sola instalación, requiriendo aislamiento lógico entre ellas pero consolidación de reportes a nivel de grupo.
- **Cumplimiento normativo**: ISO 27001 A.8.15 (segregación de datos), ISO 9001 (trazabilidad por empresa), y regulaciones locales de protección de datos.
- **Escalabilidad futura**: Posibilidad de que algunos clientes requieran aislamiento físico (instancia separada) por exigencias regulatorias específicas.
- **Federación selectiva**: Capacidad de compartir datos específicos entre empresas del mismo grupo bajo control explícito (ej: catálogo maestro de productos, proveedores globales).

**Problema a resolver**: Cómo garantizar que los datos de una empresa nunca sean accesibles por otra dentro de la misma instalación, sin sacrificar la capacidad de consolidación ni la simplicidad operativa del modelo on-premise.

## Decisión

Adoptar un **modelo híbrido de dos niveles** basado en el contexto del cliente:

### Nivel 1 (Default): Aislamiento Lógico con Row-Level Security (RLS)

Para la mayoría de clientes (grupos industriales con múltiples filiales en una misma instalación):

#### 1.1. Identificador de Empresa en Cada Registro

- Toda tabla transaccional del Core y de módulos incluye el campo `empresaId` (String, no nullable, indexado).
- El `empresaId` se inyecta automáticamente desde el contexto de sesión (no desde el cliente).
- Las entidades globales del sistema (roles de sistema, configuración de bootstrap, catálogo de módulos) NO llevan `empresaId`.

#### 1.2. Row-Level Security (RLS) en PostgreSQL

- Se activa RLS en todas las tablas con `empresaId`.
- Se crea una política automática que filtra todas las queries por el `empresaId` del usuario autenticado.
- El `empresaId` se establece en una variable de sesión de PostgreSQL (`SET app.empresa_id = '...'`) al inicio de cada request.

```sql
-- Ejemplo de política RLS
ALTER TABLE "MovimientoAlmacen" ENABLE ROW LEVEL SECURITY;

CREATE POLICY empresa_isolation ON "MovimientoAlmacen"
  USING ("empresaId" = current_setting('app.empresa_id')::text);
```

#### 1.3. Contexto de Empresa en el Core

- El modelo `Usuario` incluye `empresaId` (FK a la tabla `Empresa`).
- El modelo `Empresa` contiene: `id`, `clave`, `nombre`, `nombreEn`, `grupoIndustrialId` (nullable, para consolidación), `activa`.
- El modelo `GrupoIndustrial` (nullable) permite consolidar reportes entre empresas hermanas.
- El middleware de autenticación establece el `empresaId` en el contexto de sesión y en la variable de PostgreSQL.

#### 1.4. Federación Selectiva

- Tablas marcadas como `federated` (ej: `ProductoGlobal`, `ProveedorGlobal`) tienen `empresaId = NULL` y son accesibles por todas las empresas del grupo.
- El SDK del módulo expone un método `usarDatosFederados()` que el módulo invoca explícitamente cuando necesita acceder a datos globales.

### Nivel 2 (Opcional): Instancia Física por Empresa

Para clientes con requisitos regulatorios estrictos (banca, salud, gobierno):

#### 2.1. Despliegue Independiente

- Cada empresa tiene su propia instancia completa de CIG ONE (Core + BD + módulos).
- El despliegue se automatiza con scripts (`scripts/deploy-empresa.sh`) que clonan la configuración base y aplican personalizaciones.

#### 2.2. Federador Central (Sistema B)

- El Sistema B actúa como federador: gestiona licencias, distribuye actualizaciones y opcionalmente agrega reportes consolidados.
- El federador NUNCA tiene acceso a datos operativos de las instancias, solo a metadatos de licencias y estadísticas agregadas.

### 2.3. Migración entre Niveles

- Un cliente puede migrar del Nivel 1 al Nivel 2 sin pérdida de datos mediante scripts de exportación/importación.
- La migración inversa (Nivel 2 → Nivel 1) requiere consolidación manual de datos.

## Consecuencias

### Positivas

- **Flexibilidad**: El modelo se adapta a clientes pequeños (una empresa) y grupos industriales grandes (múltiples filiales).
- **Seguridad por diseño**: RLS garantiza aislamiento a nivel de motor de BD, no solo de aplicación.
- **Simplicidad operativa**: El Nivel 1 mantiene una sola instalación, simplificando backups, actualizaciones y monitoreo.
- **Consolidación nativa**: Los grupos industriales pueden generar reportes consolidados sin duplicar datos.
- **Cumplimiento normativo**: RLS satisface requisitos de segregación de datos de ISO 27001 y regulaciones locales.
- **Escalabilidad futura**: El Nivel 2 está disponible para clientes con requisitos estrictos sin modificar el código del Core.

### Negativas

- **Complejidad en queries**: Toda query debe considerar el `empresaId` (aunque RLS lo automatiza, el desarrollador debe entender el modelo).
  - **Mitigación**: SDK del módulo con métodos `query()` que inyectan automáticamente el `empresaId` del contexto.
- **Overhead de RLS**: PostgreSQL añade un pequeño costo por cada query con RLS activo.
  - **Mitigación**: Benchmarking muestra <5% de overhead en cargas típicas de manufactura. Se monitorea continuamente.
- **Migración entre niveles**: Migrar del Nivel 1 al Nivel 2 requiere planificación y downtime.
  - **Mitigación**: Scripts automatizados y documentación detallada del proceso. Se recomienda elegir el nivel correcto desde el inicio.
- **Federación compleja**: Los datos federados requieren gobernanza explícita (quién puede crear/modificar datos globales).
  - **Mitigación**: Roles específicos (`ADMIN_GRUPAL`) con permisos granulares sobre datos federados.

### Riesgos

- **Fuga de datos por error de desarrollo**: Un desarrollador podría escribir una query que omita el `empresaId` y acceda a datos de otra empresa.
  - **Mitigación**: RLS en PostgreSQL actúa como última línea de defensa. Además, pruebas automatizadas validan que todas las queries incluyen el filtro de empresa.
- **Bypass de RLS por superusuario**: Un DBA con privilegios de superusuario puede desactivar RLS.
  - **Mitigación**: Auditoría de cambios en políticas RLS. Separación de roles: el DBA operativo no tiene permisos de superusuario en producción.
- **Consistencia en datos federados**: Conflictos al modificar datos globales desde múltiples empresas.
  - **Mitigación**: Solo el rol `ADMIN_GRUPAL` puede modificar datos federados. Se usa control de concurrencia optimista (campos `version`).
- **Complejidad en debugging**: RLS puede ocultar errores de queries que parecen correctas pero fallan por contexto de empresa incorrecto.
  - **Mitigación**: Logs detallados del contexto de empresa en cada request. Herramientas de debugging que muestran el `empresaId` activo.

## Cumplimiento Normativo

- **ISO/IEC 27001:2022 A.8.15**: Segregación de datos entre empresas mediante RLS y `empresaId` obligatorio.
- **ISO/IEC 27001:2022 A.8.25**: Desarrollo seguro con consideración de multi-tenancy desde el diseño.
- **NIST SP 800-53 SC-28**: Protection of Information at Rest (aislamiento físico opcional en Nivel 2).
- **NIST SP 800-53 AC-3**: Access Enforcement (RLS como mecanismo de control de acceso a nivel de fila).
- **NIST SP 800-53 AC-4**: Information Flow Enforcement (federación selectiva con control explícito).
- **ISO 9001:2015 §7.5**: Trazabilidad de documentos y registros por empresa.
- **GDPR / Leyes locales de protección de datos**: Aislamiento de datos personales por entidad legal.

## Alternativas Consideradas y Rechazadas

1. **Multi-tenancy SaaS puro (todos los clientes en una sola instancia)**:

   - **Rechazado** porque viola el modelo de negocio on-premise. Los clientes de manufactura industrial requieren control total de su infraestructura y no aceptan que sus datos residan en servidores del proveedor. Además, la lección aprendida del proyecto confirma: "instancias independientes + federación selectiva, NO multi-tenancy SaaS".

2. **Instancia por empresa siempre (database-per-tenant)**:

   - **Rechazado** como opción única porque es excesivo para grupos industriales con múltiples filiales que quieren consolidar reportes. Obligaría a desplegar N instancias para un grupo con N plantas, duplicando costos operativos y dificultando la visión consolidada.
   - **Nota**: Esta alternativa sigue siendo válida como Nivel 2 para clientes específicos, pero no como default.

3. **Esquema por empresa (schema-per-tenant en una misma BD)**:

   - **Rechazado** porque complica las migraciones de Prisma (un esquema por módulo ya es complejo), dificulta las queries cross-empresa para consolidación, y no ofrece ventajas significativas sobre RLS en el mismo esquema.

4. **Aislamiento solo a nivel de aplicación (sin RLS)**:

   - **Rechazado** porque es frágil: un error en una query puede exponer datos de otra empresa. RLS actúa como defensa en profundidad a nivel de motor de BD, garantizando aislamiento incluso si la aplicación tiene bugs.

5. **Sin aislamiento (todos los datos compartidos)**:

   - **Rechazado** porque viola requisitos explícitos del proyecto ("soportar múltiples empresas con aislamiento de datos") y normativas de cumplimiento. Inaceptable desde cualquier perspectiva de seguridad o negocio.

6. **Federación completa sin aislamiento (todas las empresas ven todo)**:
   - **Rechazado** porque elimina el concepto de multi-empresa. Si todas las empresas comparten todos los datos, no hay multi-tenancy, solo un sistema compartido.

---
