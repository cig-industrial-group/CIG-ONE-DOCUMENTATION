# ADR-004: Folios Monotónicos (Series No Reutilizables)

## Estado

**✅ Aceptado (2026-12-04)**

## Contexto

En un sistema de gestión de manufactura, los folios (números de identificación de documentos como órdenes de compra, salidas de almacén, inspecciones de calidad) son críticos para:

- **Trazabilidad**: Cada documento debe tener un identificador único que permita rastrearlo a lo largo del tiempo.
- **Auditoría**: Los folios se usan en etiquetas impresas, referencias cruzadas y reportes legales.
- **Cumplimiento normativo**: Estándares como ISO 9001 exigen que los documentos críticos tengan identificadores únicos y no reutilizables.

Si un folio se reutiliza (ej: se elimina un documento y se crea otro con el mismo folio), se genera confusión, errores de trazabilidad y posibles violaciones de cumplimiento.

## Decisión

Implementar **series de folios monotónicas** con las siguientes características:

### Modelo de Datos

- Tabla `SecuenciaFolio` con campos:
  - `clave`: Serie del folio (ej: `SAL-20261204`, `OC-20261204`).
  - `ultimo`: Último número emitido en la serie.
  - `actualizadoEn`: Timestamp de la última emisión.

### Lógica de Emisión

1. **Transacción atómica**: La emisión de un folio se realiza dentro de una transacción con nivel de aislamiento `SERIALIZABLE` para prevenir condiciones de carrera.
2. **Incremento atómico**: Se ejecuta `UPDATE SecuenciaFolio SET ultimo = ultimo + 1 WHERE clave = <serie> RETURNING ultimo`.
3. **Folio final**: Se concatena el prefijo de la serie con el número incrementado (ej: `SAL-20261204-0001`).

### Invariante Estructural

- **Un folio emitido es único para siempre**: Aunque el documento asociado se elimine, el número de folio jamás se reutiliza.
- **La serie jamás retrocede**: El campo `ultimo` solo se incrementa, nunca se decrementa.

## Consecuencias

### Positivas

- **Trazabilidad garantizada**: Cada documento tiene un identificador único e irrepetible.
- **Cumplimiento normativo**: Satisface requisitos de ISO 9001 y otros estándares de calidad.
- **Simplicidad**: El modelo es simple y fácil de auditar.

### Negativas

- **Espaciado en folios**: Si se emite un folio y el documento se elimina, el número se pierde (no se reutiliza). Esto puede generar "huecos" en la secuencia.
  - **Mitigación**: Esto es aceptable y preferible a la reutilización. Los huecos se documentan en la bitácora de auditoría.

### Riesgos

- **Condiciones de carrera**: Si dos transacciones intentan emitir un folio simultáneamente, podrían obtener el mismo número.
  - **Mitigación**: Uso de transacciones `SERIALIZABLE` y bloqueo pessimista (`FOR UPDATE`).

## Cumplimiento Normativo

- **ISO 9001:2015 §7.5**: Control de documentos y registros (identificadores únicos).
- **NIST SP 800-53 AU-2**: Registro de eventos (cada emisión de folio queda auditada).
- **ISO/IEC 27001 A.8.15**: Integridad de datos (folios no reutilizables).

## Alternativas Consideradas y Rechazadas

1. **Folios basados en UUID**: Rechazado porque no son legibles por humanos y no permiten secuencias ordenadas.
2. **Folios reutilizables tras eliminación**: Rechazado porque viola requisitos de trazabilidad y cumplimiento normativo.
3. **Folios generados en la aplicación (sin base de datos)**: Rechazado porque es vulnerable a condiciones de carrera y no garantiza unicidad en entornos distribuidos.
