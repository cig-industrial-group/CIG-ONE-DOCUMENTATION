# TASK-002 — Núcleo de Integridad Numérica: Objetos de Valor de Dominio

> **Documento de tarea autónoma.** Todo lo necesario para ejecutar está aquí. Lo que no esté aquí **no se improvisa**: se pregunta o se reporta como bloqueo.

## 1. Identificación

| Campo | Valor |
|---|---|
| **Número de tarea** | TASK-002 |
| **Título** | Núcleo de Integridad Numérica: Objetos de Valor de dominio con aritmética exacta |
| **Proyecto** | CIG ONE — CABALLERO INDUSTRIAL GROUP |
| **Titular** | Emmanuel Caballero de la Rosa |
| **Dependencias** | TASK-001 completada y verificada |
| **Bloquea a** | TASK-003 (CIG CORE: eventos de dominio) y cualquier módulo que use cantidades o costos |
| **Prioridad** | CRÍTICA — fundacional de dominio |
| **Documentos rectores** | `01-VISION.md`, `02-MISION.md`, `03-INFORMACION-GENERAL.md`, `COPYRIGHT.md`, `DEVELOPER.md`, ADR-001, ADR-002 |

## 2. Contexto

CIG ONE es un ecosistema empresarial industrial donde la precisión numérica es **no negociable**. Los cálculos de cantidades de inventario, costos unitarios y medidas industriales deben ser **matemáticamente exactos** en todo el recorrido: entrada HTTP → dominio → persistencia → salida JSON → UI.

JavaScript (y por extensión TypeScript) usa aritmética de punto flotante IEEE 754, lo cual produce resultados como:
- `0.1 + 0.2 = 0.30000000000000004` (no `0.3`)
- `0.1 * 3 = 0.30000000000000004` (no `0.3`)
- `1.1 + 2.2 = 3.3000000000000003` (no `3.3`)

En un sistema de manufactura donde se calculan costos, inventarios y medidas, estos errores son **inaceptables**. La solución es usar aritmética de precisión arbitraria mediante la librería `decimal.js`, que es la misma que Prisma usa internamente para su tipo `Prisma.Decimal`.

Esta tarea implementa **Objetos de Valor (Value Objects)** que envuelven `decimal.js`, imponiendo validaciones estrictas en el momento de la construcción y garantizando que ningún cálculo posterior pueda reintroducir imprecisión.

## 3. Visión

Que ningún valor numérico de dominio en CIG ONE pueda ser representado, calculado o serializado con pérdida de precisión, en ninguna capa del sistema, en ningún momento del ciclo de vida del dato.

## 4. Meta

Eliminar por completo el uso de `number`, `float`, `double`, `parseFloat`, `Number()`, `+valor`, `toFixed` y cualquier primitivo de punto flotante de JavaScript para representar cantidades, costos o medidas dentro del núcleo de dominio.

## 5. Objetivo

Implementar el núcleo de Objetos de Valor numéricos en `packages/core/src/domain/value-objects/`, con:
- Clase base inmutable.
- `Cantidad` (15 enteros / 6 decimales, estrictamente `> 0`).
- `CostoUnitario` (15 enteros / 4 decimales, `>= 0`).
- Aritmética exacta (suma, resta, multiplicación, división, comparación).
- Conversión bidireccional con `Prisma.Decimal` (que es `decimal.js` internamente).
- Serialización canónica a `string` para JSON.
- Pruebas unitarias al 100% de ramas, incluyendo casos de borde y pruebas de aritmética exacta.
- **Cero** dependencias de UI, BD o red en la capa de dominio.

## 6. Rol

**Arquitecto de Dominio Sénior** con especialidad en DDD (Domain-Driven Design), aritmética de precisión arbitraria y diseño de Objetos de Valor.

## 7. Misión

Diseñar e implementar un núcleo numérico **agnóstico, inmutable, fail-closed y verificable empíricamente**, de modo que cualquier valor inválido sea rechazado en el momento de la construcción y ningún cálculo posterior pueda reintroducir imprecisión.

## 8. Entorno de ejecución

| Recurso | Valor |
|---|---|
| SO | Linux |
| RAM | 4 GB |
| Privilegios | Sin `sudo` |
| Dependencia de TASK-001 | Monorepo funcional, PostgreSQL portable corriendo en `127.0.0.1:5433`, `pnpm verify` en verde |
| Herramientas disponibles | `node`, `pnpm`, `vitest`, `prisma` |

**Presupuesto de recursos adicional:** Vitest `maxWorkers=2`. Las pruebas de este paquete son puras (sin BD) y deben correr en <5 s.

## 9. Archivos involucrados (estructura exacta a generar)

```text
packages/core/
├── src/
│   ├── domain/
│   │   ├── errors/
│   │   │   ├── domain-error.ts
│   │   │   └── __tests__/
│   │   │       └── domain-error.spec.ts
│   │   └── value-objects/
│   │       ├── base-value-object.ts
│   │       ├── cantidad.ts
│   │       ├── costo-unitario.ts
│   │       ├── __tests__/
│   │       │   ├── base-value-object.spec.ts
│   │       │   ├── cantidad.spec.ts
│   │       │   ├── costo-unitario.spec.ts
│   │       │   └── aritmetica-exacta.spec.ts  # pruebas de precisión matemática
│   │       └── index.ts
│   ├── infrastructure/
│   │   └── prisma/
│   │       ├── decimal-adapter.ts            # conversión bidireccional con Prisma.Decimal
│   │       └── __tests__/
│   │           └── decimal-adapter.spec.ts
│   └── index.ts                              # API pública del paquete
├── package.json                              # añade decimal.js como dependencia
├── tsconfig.json
└── vitest.config.ts
```

**Prohibido crear en esta tarea:** endpoints HTTP, rutas Next.js, componentes React, servicios de persistencia, módulos de negocio, bus de eventos, autenticación.

## 10. Estándares aplicables

| Marco | Aplicación concreta |
|---|---|
| **DDD — Value Objects** | Inmutabilidad, igualdad por valor, sin identidad propia |
| **SOLID — SRP** | Cada Objeto de Valor tiene una sola razón de cambio: su regla de negocio |
| **SOLID — DIP** | El dominio no depende de Prisma; el adaptador depende del dominio |
| **NIST SP 800-53 — SI-10** | Validación estricta en la frontera de entrada |
| **ISO/IEC 27001:2022 — A.8.28** | Codificación segura, prevención de desbordamiento |
| **OWASP ASVS v4 — V5** | Validación de entrada y prevención de inyección de datos |
| **ADR-002** | Uso de PostgreSQL `NUMERIC` y Prisma `Decimal` para integridad numérica |

## 11. Prohibiciones (violación = tarea rechazada)

**Aritmética**
1. 🚫 `parseFloat`, `Number()`, `+valor`, `valor | 0`, `Math.round`, `Math.floor`, `Math.ceil`, `toFixed`, `toPrecision`, `toExponential` sobre valores de dominio.
2. 🚫 Operadores `+`, `-`, `*`, `/` entre valores de dominio (deben pasar por métodos explícitos: `sumar`, `restar`, `multiplicar`, `dividir`).
3. 🚫 Comparaciones con `===`, `>`, `<` entre valores de dominio (deben pasar por `esIgualA`, `esMayorQue`, `esMenorQue`).
4. 🚫 Cualquier cálculo que produzca un `number` de JavaScript como resultado intermedio de dominio.

**Construcción**
5. 🚫 Constructor público. Toda instanciación debe pasar por un método estático (`crear` o `desde`) que valide.
6. 🚫 Devolver `null`, `undefined`, `false` o un valor por defecto silencioso ante entrada inválida. **Siempre lanzar `DomainError` con mensaje descriptivo y código estable.**
7. 🚫 Mutabilidad posterior a la construcción. El objeto debe estar congelado (`Object.freeze`) o con propiedades `readonly` + getter.

**Dependencias**
8. 🚫 Importar `react`, `next`, `@prisma/client`, `express`, `nestjs`, `zod`, o cualquier framework en `src/domain/`. Solo `decimal.js` y TypeScript.
9. 🚫 Importar `@prisma/client` en `src/domain/`. El adaptador vive en `src/infrastructure/prisma/`.
10. 🚫 Dependencias circulares entre archivos del paquete.

**Pruebas**
11. 🚫 Pruebas que no fallen ante violaciones. Cada regla de negocio debe tener al menos una prueba positiva y una negativa.
12. 🚫 Mocks de `decimal.js`. Se usa la librería real.
13. 🚫 Cobertura < 100% en ramas de validación.

**Integración**
14. 🚫 Conversión implícita a `number` en cualquier punto del flujo.
15. 🚫 Serialización a JSON que produzca `number` (debe ser `string` canónica).
16. 🚫 Pérdida de precisión en la conversión `Prisma.Decimal ↔ Cantidad`/`CostoUnitario`.

## 12. Alcance

**Dentro:** Objetos de Valor `Cantidad` y `CostoUnitario`, clase base, errores de dominio, adaptador Prisma, pruebas unitarias, documentación de reglas de negocio.

**Fuera:** Validación de entrada HTTP (Zod schemas — TASK posterior), persistencia directa, endpoints, UI, otros Objetos de Valor no numéricos (fechas, folios, etc. — tareas posteriores).

## 13. Cómo debe trabajar

### Fase 0 — Reconocimiento y contrato con TASK-001
1. Verificar que `pnpm verify` de TASK-001 está en verde.
2. Confirmar que `packages/core` existe como workspace y compila.
3. Documentar en `docs/EVIDENCIA-TASK-002.md` §1 la versión exacta de `decimal.js` a usar y su SHA-256 en el lockfile.

### Fase 1 — Errores de dominio
4. Implementar `DomainError` con:
   - `code: string` (estable, en inglés, en MAYÚSCULAS_SNAKE, ej. `CANTIDAD_NEGATIVA`).
   - `message: string` (descriptivo, en español, para humanos).
   - `context?: Record<string, unknown>` (datos estructurados para logs, sin secretos).
   - Hereda de `Error` con `name = 'DomainError'`.
   - Pruebas: construcción, herencia, serialización a JSON sin pérdida de `code`.

### Fase 2 — Clase base `BaseValueObject<T>`
5. Clase abstracta genérica con:
   - Constructor `protected` que recibe `T` y congela la instancia.
   - `getValue(): T` (readonly).
   - `equals(other: this): boolean` (comparación por valor profundo para objetos, por igualdad para primitivos).
   - `toString(): string`.
   - `toJSON(): string | number | object` (debe ser seguro para `JSON.stringify`).
6. Pruebas: inmutabilidad (intentar modificar `value` lanza en strict mode o no tiene efecto), igualdad por valor, no-identidad.

### Fase 3 — `Cantidad`
7. Reglas de negocio:
   - **Escala máxima:** 6 decimales.
   - **Magnitud máxima:** 15 dígitos enteros.
   - **Signo:** estrictamente `> 0` (cero y negativos rechazados).
   - **Entrada aceptada:** `string` (canónica), `Decimal` (de `decimal.js`), **nunca** `number` directamente. Si se recibe `number`, se rechaza con `DomainError` `CANTIDAD_DESDE_NUMBER_PROHIBIDO` (la conversión debe hacerse explícitamente por el llamador con `String(valor)` bajo su responsabilidad, documentando el riesgo).
8. Métodos:
   - `static crear(valor: string | Decimal): Cantidad`
   - `static desdePrisma(valor: Prisma.Decimal): Cantidad` (en el adaptador, no aquí)
   - `sumar(otra: Cantidad): Cantidad`
   - `restar(otra: Cantidad): Cantidad` (puede resultar en valor ≤ 0 → lanza `CANTIDAD_RESULTADO_NO_POSITIVO`)
   - `multiplicar(factor: Decimal | string): Cantidad` (el factor NO es Cantidad; es un escalar adimensional)
   - `dividir(divisor: Decimal | string): Cantidad` (divisor cero lanza `DIVISION_POR_CERO`)
   - `esMayorQue`, `esMenorQue`, `esIgualA`, `esMayorOIgualQue`, `esMenorOIgualQue`
   - `min(otra)`, `max(otra)`
   - `aPrisma(): Decimal` (en el adaptador)
   - `aString(): string` (canónico, sin ceros a la derecha innecesarios)
9. Pruebas obligatorias (mínimo):
   - Creación válida desde string (`"10"`, `"10.5"`, `"10.123456"`, `"0.000001"`, `"999999999999999.999999"`).
   - Rechazo de: `""`, `"abc"`, `"10.1234567"` (7 decimales), `"1000000000000000"` (16 enteros), `"0"`, `"-1"`, `null`, `undefined`, `NaN`, `Infinity`.
   - Rechazo explícito de `number` (incluso `10` sin decimales).
   - Aritmética exacta: `0.1 + 0.2 = 0.3` (no `0.30000000000000004`).
   - Redondeo: `Cantidad.crear("10.1234565")` lanza (7 decimales).
   - Resta que produce cero o negativo lanza.
   - División por cero lanza.
   - Inmutabilidad: el valor interno no cambia tras operaciones (devuelven nuevas instancias).

### Fase 4 — `CostoUnitario`
10. Reglas de negocio:
    - **Escala máxima:** 4 decimales (práctica contable: subcentavos).
    - **Magnitud máxima:** 15 dígitos enteros.
    - **Signo:** `>= 0` (cero permitido — producto sin costo definido; negativos rechazados).
11. Métodos análogos a `Cantidad`, con la diferencia del signo y la escala.
12. Pruebas análogas, incluyendo:
    - `"0"` es válido.
    - `"-0.01"` es rechazado.
    - `"10.12345"` es rechazado (5 decimales).
    - Multiplicación `CostoUnitario × Cantidad` → produce un `Decimal` (no un CostoUnitario ni una Cantidad; es un valor monetario total, que será otro Objeto de Valor en tarea posterior).

### Fase 5 — Adaptador Prisma
13. `packages/core/src/infrastructure/prisma/decimal-adapter.ts`:
    - `cantidadDesdePrisma(d: Prisma.Decimal): Cantidad`
    - `cantidadAPrisma(c: Cantidad): Prisma.Decimal`
    - `costoDesdePrisma(d: Prisma.Decimal): CostoUnitario`
    - `costoAPrisma(c: CostoUnitario): Prisma.Decimal`
    - **Verificación de integridad:** el adaptador debe validar que la conversión ida y vuelta no pierde precisión. Prueba: `cantidadAPrisma(cantidadDesdePrisma(x)).equals(x)` para valores representativos.
14. Este archivo **sí** puede importar `@prisma/client` (está en `infrastructure/`, no en `domain/`).

### Fase 6 — Pruebas de aritmética exacta
15. `aritmetica-exacta.spec.ts`: casos que demuestran que la aritmética es **exacta**, no aproximada:
    - `0.1 + 0.2 = 0.3` exacto.
    - `0.1 * 3 = 0.3` exacto (no `0.30000000000000004`).
    - `1.1 + 2.2 = 3.3` exacto.
    - Acumulación de 1000 sumas de `0.1` = `100.0` exacto.
    - División `1 / 3` produce un valor con 6 decimales (escala máxima de Cantidad), no infinito.
    - Cada caso debe verificar que el resultado es **exactamente** el esperado, sin tolerancia de error.

### Fase 7 — API pública del paquete
16. `packages/core/src/index.ts` exporta **solo**:
    - `DomainError`
    - `BaseValueObject`
    - `Cantidad`
    - `CostoUnitario`
    - Los adaptadores Prisma bajo un sub-namespace `prisma` (ej. `import { prisma } from '@cig/core'`).
17. Nada de `domain/` interno se expone directamente.

### Fase 8 — Integración con TASK-001
18. Añadir una prueba de integración (no unitaria) que:
    - Conecta al PostgreSQL portable de TASK-001.
    - Inserta un registro en `core_healthcheck` con un `Cantidad` convertido a `Prisma.Decimal`.
    - Lee el registro y lo convierte de vuelta a `Cantidad`.
    - Verifica `equals` entre el original y el leído.
    - **Esta prueba es la prueba definitiva de que dominio y BD están alineados.**
19. Documentar el resultado en `docs/EVIDENCIA-TASK-002.md` §2.

### Fase 9 — Verificación y empaquetado
20. Ejecutar `pnpm verify` en la raíz: debe pasar.
21. Ejecutar `pnpm --filter @cig/core test:coverage`: debe reportar 100% en ramas de validación.
22. Actualizar `docs/EVIDENCIA-TASK-002.md` con salidas reales de todos los comandos.
23. Generar `CIG-ONE-TASK-002.zip` excluyendo `node_modules`, `tools/postgres`, `tools/pgdata`, `.env`, `coverage/`.

## 14. Entregables en `.zip`

**Archivo:** `CIG-ONE-TASK-002.zip`

| # | Entregable | Criterio |
|---|---|---|
| 1 | `DomainError` con `code`, `message`, `context` | Pruebas pasan |
| 2 | `BaseValueObject<T>` inmutable | Pruebas de inmutabilidad pasan |
| 3 | `Cantidad` con todas las reglas | 100% cobertura en validación |
| 4 | `CostoUnitario` con todas las reglas | 100% cobertura en validación |
| 5 | Adaptador Prisma bidireccional | Prueba de ida y vuelta sin pérdida |
| 6 | Suite de aritmética exacta | Casos de precisión pasan |
| 7 | Prueba de integración con PG portable | `core_healthcheck` ida y vuelta OK |
| 8 | API pública en `packages/core/src/index.ts` | Solo lo listado en §16 |
| 9 | `docs/EVIDENCIA-TASK-002.md` | Salidas reales de comandos |
| 10 | `INFORME-FINAL.md` | Qué se hizo, desviaciones, bloqueos |
| 11 | Encabezados de copyright | En el 100% de archivos fuente |

## 15. Criterios de aceptación (Definition of Done)

Cada punto se demuestra con salida de comando en `EVIDENCIA-TASK-002.md`. **Sin evidencia, no está hecho.**

- [ ] `pnpm --filter @cig/core test` termina en 0.
- [ ] `pnpm --filter @cig/core test:coverage` reporta ≥ 100% en ramas de validación.
- [ ] `grep -rn "parseFloat\|Number(\|toFixed\|Math\.round" packages/core/src/domain/` no devuelve coincidencias.
- [ ] `grep -rn "from 'react'\|from 'next'\|from '@prisma/client'" packages/core/src/domain/` no devuelve coincidencias.
- [ ] Todas las pruebas de aritmética exacta pasan.
- [ ] La prueba de integración con PG portable demuestra ida y vuelta sin pérdida.
- [ ] `pnpm verify` en la raíz sigue en verde (TASK-001 no se rompió).
- [ ] `dependency-cruiser` no reporta nuevas violaciones.
- [ ] `gitleaks` sin hallazgos.
- [ ] El ZIP se extrae en directorio limpio y todas las pruebas pasan.

## 16. Qué NO debe hacer (conducta)

- **No improvisar reglas de negocio.** Si una regla no está en esta tarea, no se inventa. Se reporta como pregunta.
- **No relajar una prohibición porque "es más cómodo".** La prohibición es el entregable.
- **No convertir `number` a `string` silenciosamente dentro del dominio.** Si el llamador tiene un `number`, debe convertirlo explícitamente antes de llamar a `Cantidad.crear`, asumiendo la responsabilidad de la conversión.
- **No añadir métodos de conveniencia no especificados** (ej. `fromJSON`, `clone`, `valueOf`). Cada método público debe estar justificado en esta tarea.
- **No tocar TASK-001.** Si algo de TASK-001 estorba, se reporta; no se modifica.
- **No simular éxito.** Prohibido `|| true`, `--force`, `--no-verify`, o desactivar reglas.
- **No ocultar errores.** Un fallo documentado vale más que un éxito falso.

## 17. Protocolo de bloqueo

Si algo es inviable:
1. Detener esa fase.
2. Registrar en `INFORME-FINAL.md`: qué se intentó, comando exacto, error literal, causa raíz, impacto, **alternativa propuesta**.
3. Continuar con fases independientes.
4. Marcar la tarea como **PARCIAL — BLOQUEADA**, nunca como completada.

## 18. Trazabilidad

| Requisito | Control que lo garantiza | Evidencia |
|---|---|---|
| ADR-002 — NUMERIC exacto | `decimal.js` en dominio + `@db.Decimal` en BD | Prueba de integración §18 |
| NIST SI-10 — validación de entrada | `DomainError` en constructores | Cobertura 100% |
| DDD — Value Objects | `BaseValueObject` con `Object.freeze` | Pruebas de inmutabilidad |
| SOLID SRP | Un archivo por Objeto de Valor | Estructura de §9 |
| SOLID DIP | Adaptador Prisma en `infrastructure/` | `grep` de imports |
| ISO 27001 A.8.28 — codificación segura | Prohibición de primitivos flotantes | `grep` de prohibiciones |
| OWASP A05 — configuración | Fail-closed en constructores | Pruebas negativas |

---

**Fin de TASK-002.**

---