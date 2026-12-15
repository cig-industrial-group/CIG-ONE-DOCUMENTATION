# ADR-009: PostgreSQL 16+ Obligatorio

## Estado

**✅ Aceptado (2026-12-04)**

## Contexto

CIG ONE requiere un motor de base de datos que:

- Soporte tipos numéricos exactos (`NUMERIC`) con precisión arbitraria.
- Soporte transacciones con nivel de aislamiento `SERIALIZABLE` para folios monotónicos.
- Soporte JSON nativo para almacenamiento de permisos y configuraciones.
- Tenga características de seguridad avanzadas (Row-Level Security, cifrado en reposo).
- Sea ampliamente soportado y documentado.

## Decisión

Adoptar **PostgreSQL 16+** como motor de base de datos obligatorio.

### Justificación

- **Tipos numéricos exactos**: `NUMERIC` nativo con precisión arbitraria.
- **Transacciones avanzadas**: Soporte completo de `SERIALIZABLE` y bloqueo pessimista.
- **JSON nativo**: Tipos `JSONB` eficientes para almacenamiento de datos semi-estructurados.
- **Seguridad**: Row-Level Security, cifrado en reposo, autenticación por certificado.
- **Ecosistema**: Ampliamente soportado por Prisma ORM, herramientas de administración y proveedores de hosting.

## Consecuencias

### Positivas

- **Funcionalidades avanzadas**: Acceso a características de base de datos de clase empresarial.
- **Seguridad mejorada**: Row-Level Security y cifrado en reposo.
- **Escalabilidad**: Soporte para particionamiento, replicación y clustering.

### Negativas

- **Complejidad operativa**: PostgreSQL requiere más configuración y mantenimiento que SQLite.
  - **Mitigación**: Scripts de despliegue automatizados (`deploy.sh`, `docker-compose.yml`).

### Riesgos

- **Vendor lock-in**: Dependencia de características específicas de PostgreSQL.
  - **Mitigación**: Uso de Prisma ORM para abstraer la capa de persistencia (aunque se usan anotaciones específicas de PostgreSQL como `@db.Decimal`).

## Cumplimiento Normativo

- **ISO/IEC 27001 A.8.15**: Integridad de datos impuesta por el motor de base de datos.
- **NIST SP 800-53 SC-28**: Cifrado de información en reposo.

## Alternativas Consideradas y Rechazadas

1. **SQLite**: Rechazado porque no soporta `NUMERIC` exacto (usa `REAL` que es punto flotante) y no escala para múltiples usuarios concurrentes.
2. **MySQL**: Rechazado porque su implementación de `NUMERIC` es menos precisa que PostgreSQL y no soporta `SERIALIZABLE` de forma tan robusta.
3. **MongoDB**: Rechazado porque es NoSQL y no soporta transacciones ACID completas ni tipos numéricos exactos.
