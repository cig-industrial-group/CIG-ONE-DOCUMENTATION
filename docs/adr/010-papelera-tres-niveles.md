# ADR-010: Papelera de Tres Niveles (Ciclo de Vida de Entidades)

## Estado

**✅ Aceptado (2026-12-04)**

## Contexto

En un sistema de manufactura, las entidades (productos, almacenes, usuarios) pueden eliminarse por error o por obsolescencia. Un borrado inmediato y definitivo es peligroso porque:

- No hay forma de recuperar la entidad si fue un error.
- Se pierde el historial asociado (movimientos, auditoría).

Por otro lado, mantener todas las entidades indefinidamente ocupa espacio y complica las consultas.

## Decisión

Implementar una **papelera de tres niveles** con las siguientes características:

### Nivel 1: Desactivar (Reversible)

- La entidad se marca como `activo = false`.
- No aparece en listados por defecto, pero puede reactivarse.
- El historial asociado permanece intacto.

### Nivel 2: Enviar a Papelera (Restaurable por 30 días)

- La entidad se elimina de la tabla principal y se crea un registro en la tabla `Papelera`.
- El registro en `Papelera` contiene un snapshot completo de la entidad (en formato JSON).
- El registro tiene un campo `expiraEn = eliminadoEn + 30 días`.
- Durante 30 días, la entidad puede restaurarse (se recrea en la tabla principal con el mismo `id`).

### Nivel 3: Purgar (Definitivo)

- Tras 30 días, el registro en `Papelera` se purga (se elimina el snapshot JSON).
- La fila en `Papelera` permanece como bitácora (con `estado = PURGADO`), pero sin datos.
- La entidad no puede restaurarse.

## Consecuencias

### Positivas

- **Recuperación de errores**: Las entidades pueden recuperarse durante 30 días.
- **Trazabilidad**: La bitácora de papelera permite auditar quién eliminó qué y cuándo.
- **Limpieza automática**: Las entidades purgadas no ocupan espacio indefinidamente.

### Negativas

- **Complejidad adicional**: Requiere lógica de papelera en cada módulo.
  - **Mitigación**: Se proporciona una implementación base reutilizable.

### Riesgos

- **Eliminación accidental de entidades críticas**: Si un administrador purga una entidad crítica, no hay forma de recuperarla.
  - **Mitigación**: Solo roles con permiso `papelera.purgar` pueden purgar. Se requiere confirmación explícita.

## Cumplimiento Normativo

- **ISO 9001:2015 §7.5**: Control de registros (recuperación de registros eliminados por error).
- **NIST SP 800-53 AU-2**: Registro de eventos (bitácora de eliminaciones).
- **ISO/IEC 27001 A.8.15**: Integridad de registros (bitácora inmutable de eliminaciones).

## Alternativas Consideradas y Rechazadas

1. **Borrado inmediato y definitivo**: Rechazado porque no permite recuperación de errores.
2. **Soft delete simple (solo `activo = false`)**: Rechazado porque no permite limpieza de entidades obsoletas.
3. **Papelera indefinida**: Rechazado porque ocupa espacio indefinidamente y complica las consultas.
