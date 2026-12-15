# ADR-008: Referencias Suaves + Snapshots para Ledger Inmutable

## Estado

**✅ Aceptado (2026-12-04)**

## Contexto

En un sistema de manufactura, el historial de movimientos (entradas, salidas, ajustes) debe ser inmutable y sobrevivir a la eliminación de entidades referenciadas (productos, almacenes, usuarios). Si se usan Foreign Keys (FK) estrictas:

- Al eliminar un producto, se borra todo su historial de movimientos (violación de auditoría).
- Al eliminar un usuario, se pierde la trazabilidad de quién realizó cada movimiento.

## Decisión

Implementar **referencias suaves + snapshots** con las siguientes características:

### Referencias Suaves

- Las tablas transaccionales (ej: `Movimiento`) no tienen Foreign Keys hacia entidades de negocio (Producto, Almacén, Usuario).
- En su lugar, almacenan el `id` como string (referencia suave).

### Snapshots

- Las tablas transaccionales almacenan snapshots de los datos relevantes al momento del registro:
  - `productoSku`, `productoNombre`, `productoUnidad`.
  - `almacenOrigenCodigo`, `almacenOrigenNombre`.
  - `usuarioNombre`.
- Estos snapshots permiten que el historial sea autosuficiente y legible incluso si la entidad original se elimina.

### Re-vinculación

- Si una entidad eliminada se restaura (desde la papelera) con el mismo `id`, el historial se re-vincula automáticamente (porque la referencia suave apunta al mismo `id`).

## Consecuencias

### Positivas

- **Historial inmutable**: El historial sobrevive a eliminaciones de entidades referenciadas.
- **Trazabilidad completa**: Cada movimiento es autosuficiente y legible.
- **Flexibilidad**: Permite restaurar entidades sin perder el historial.

### Negativas

- **Redundancia de datos**: Los snapshots ocupan espacio adicional en la base de datos.
  - **Mitigación**: El espacio adicional es negligible comparado con el beneficio de trazabilidad.

### Riesgos

- **Inconsistencia de snapshots**: Si una entidad se modifica, los snapshots antiguos no se actualizan.
  - **Mitigación**: Esto es intencional. Los snapshots reflejan el estado al momento del registro, no el estado actual.

## Cumplimiento Normativo

- **ISO 9001:2015 §7.5**: Control de registros (historial inmutable y trazable).
- **NIST SP 800-53 AU-2**: Registro de eventos (historial completo de movimientos).
- **ISO/IEC 27001 A.8.15**: Integridad de registros de auditoría.

## Alternativas Consideradas y Rechazadas

1. **Foreign Keys estrictas con CASCADE**: Rechazado porque borra el historial al eliminar entidades.
2. **Foreign Keys estrictas con SET NULL**: Rechazado porque pierde información (no se sabe qué producto/almacén/usuario estaba involucrado).
3. **Tablas de auditoría separadas**: Rechazado por complejidad excesiva y dificultad de consulta.
