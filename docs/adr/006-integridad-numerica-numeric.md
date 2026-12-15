# ADR-006: Integridad Numérica Exacta (NUMERIC nativo de PostgreSQL)

## Estado

**✅ Aceptado (2026-12-04)**

## Contexto

En un sistema de manufactura, las cantidades, costos y medidas deben representarse con precisión exacta. El uso de tipos de punto flotante (`Float`, `Double`, `Real`) introduce errores de redondeo que pueden acumularse y generar discrepancias críticas:

- Ejemplo: `0.1 + 0.2 = 0.30000000000000004` (en punto flotante IEEE 754).
- En un sistema de inventario, esto puede generar diferencias entre el stock físico y el stock en sistema.
- En un sistema contable, esto puede generar discrepancias en reportes financieros.

## Decisión

Implementar **integridad numérica exacta** usando `NUMERIC` nativo de PostgreSQL con las siguientes características:

### Modelo de Datos

- Todos los campos de cantidad, costo o medida usan el tipo `Decimal` de Prisma con anotación `@db.Decimal(precision, escala)`:
  - Cantidades: `Decimal @db.Decimal(15, 6)` (15 dígitos en total, 6 decimales).
  - Costos: `Decimal @db.Decimal(15, 4)` (15 dígitos en total, 4 decimales).

### Validación en la Frontera

- Todas las entradas de usuario se validan mediante la función `aDecimal()` en `src/lib/numerico.ts`.
- Esta función convierte strings a `Decimal` de Prisma, rechazando valores fuera de dominio (ej: más de 15 dígitos, caracteres no numéricos).

### Contrato JSON

- `Prisma.Decimal` se serializa a `string` en las respuestas JSON (para preservar precisión en JavaScript).
- El frontend recibe strings y los convierte a `Decimal` para operaciones aritméticas.

## Consecuencias

### Positivas

- **Precisión exacta**: No hay errores de redondeo en operaciones aritméticas.
- **Integridad impuesta por el motor**: PostgreSQL rechaza valores fuera de dominio, no solo la aplicación.
- **Agregaciones nativas**: Operaciones como `SUM()` en SQL operan directamente sobre `NUMERIC` sin pérdida de precisión.

### Negativas

- **Performance ligeramente inferior**: `NUMERIC` es más lento que `Float` en operaciones aritméticas.
  - **Mitigación**: Para el caso de uso de CIG ONE (cantidades de inventario, no cálculos científicos), la diferencia es negligible.

### Riesgos

- **Errores de conversión en el frontend**: Si el frontend usa `Number` de JavaScript en lugar de `Decimal`, puede introducir errores.
  - **Mitigación**: Uso estricto de librerías como `decimal.js` en el frontend para operaciones aritméticas.

## Cumplimiento Normativo

- **NIST SP 800-53 SI-10**: Validación e integridad de la información en reposo.
- **ISO/IEC 27001 A.8.15**: Integridad de datos impuesta por el motor de base de datos.
- **Prácticas contables**: Cumple con principios de precisión en reportes financieros.

## Alternativas Consideradas y Rechazadas

1. **Float/Double**: Rechazado por errores de redondeo inaceptables en manufactura y contabilidad.
2. **Decimal como String/TEXT**: Rechazado porque impide agregaciones nativas en SQL y añade complejidad de conversión.
3. **Integer con escala implícita** (ej: almacenar centavos como enteros): Rechazado por complejidad de conversión y falta de flexibilidad en escalas.
