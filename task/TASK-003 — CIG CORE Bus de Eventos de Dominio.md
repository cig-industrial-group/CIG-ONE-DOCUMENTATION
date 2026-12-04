# TASK-003 — CIG CORE: Bus de Eventos de Dominio

> **Documento de tarea autónoma.** Todo lo necesario para ejecutar está aquí. Lo que no esté aquí **no se improvisa**: se pregunta o se reporta como bloqueo.

## 1. Identificación

| Campo | Valor |
|---|---|
| **Número de tarea** | TASK-003 |
| **Título** | CIG CORE: Bus de Eventos de Dominio con tipado estricto y preparación para extracción |
| **Proyecto** | CIG ONE — CABALLERO INDUSTRIAL GROUP |
| **Titular** | Emmanuel Caballero de la Rosa |
| **Dependencias** | TASK-001 y TASK-002 completadas y verificadas |
| **Bloquea a** | TASK-004 (CIG CORE: auditoría inmutable) y todos los módulos de negocio |
| **Prioridad** | CRÍTICA — habilitador de comunicación entre módulos |
| **Documentos rectores** | `01-VISION.md`, `02-MISION.md`, `03-INFORMACION-GENERAL.md`, `COPYRIGHT.md`, `DEVELOPER.md`, ADR-001, ADR-002 |

## 2. Contexto

CIG ONE es un ecosistema empresarial industrial construido como **monolito modular con preparación para extracción gradual** (ADR-001). Una de las reglas inquebrantables de esta arquitectura es:

> **Los módulos nunca se llaman directamente entre sí. Toda comunicación se realiza mediante eventos de dominio (asíncronos) o comandos (síncronos validados por CIG CORE).**

Esta tarea implementa el **Bus de Eventos de Dominio** dentro de CIG CORE. El bus es el mecanismo que permite a los módulos publicar eventos (ej. "MaterialInspeccionado", "StockActualizado") y suscribirse a eventos de otros módulos, sin conocer sus detalles internos.

En un monolito, el bus puede implementarse en memoria (sin red), pero debe estar diseñado con una **interfaz abstracta** que permita reemplazarlo por un sistema distribuido (RabbitMQ, Kafka, Redis Pub/Sub) cuando un módulo se extraiga a un microservicio. Esta preparación es lo que hace que la extracción sea trivial en el futuro.

El bus debe garantizar:
- **Tipado estricto:** cada evento tiene un esquema validado (Zod).
- **Inmutabilidad:** los eventos no pueden modificarse después de publicarse.
- **Trazabilidad:** cada evento publicado se registra con metadatos (timestamp, publicador, correlación).
- **Resiliencia:** si un handler falla, no bloquea a los demás (retry con backoff, dead-letter queue en memoria).
- **Desacoplamiento:** los módulos no conocen a los suscriptores, solo publican eventos.

## 3. Visión

Que ningún módulo de CIG ONE necesite conocer la implementación interna de otro módulo para comunicarse con él, y que toda comunicación inter-módulo sea **tipada, validada, trazable y reemplazable** sin cambiar el código de los módulos.

## 4. Meta

Implementar un bus de eventos de dominio que permita a los módulos comunicarse mediante eventos asíncronos, con tipado estricto, validación de esquemas, registro de auditoría y preparación para extracción a microservicios.

## 5. Objetivo

Implementar en `packages/core/src/infrastructure/events/`:
- Interfaz abstracta `EventBus` (para permitir múltiples implementaciones).
- Implementación en memoria `InMemoryEventBus` (para el monolito).
- Sistema de tipado de eventos con Zod schemas en `packages/contracts`.
- Mecanismo de publicación y suscripción con validación.
- Registro de eventos publicados (para auditoría y debugging).
- Manejo de errores en handlers (retry, dead-letter queue).
- Pruebas unitarias y de integración.
- **Cero** lógica de negocio en CIG CORE (solo infraestructura).

## 6. Rol

**Arquitecto de Software Sénior** con especialidad en patrones de mensajería, sistemas de eventos y diseño de interfaces abstractas para preparación de extracción.

## 7. Misión

Diseñar e implementar un bus de eventos de dominio **tipado, validado, trazable y reemplazable**, de modo que los módulos puedan comunicarse sin acoplamiento y la extracción futura a microservicios sea trivial.

## 8. Entorno de ejecución

| Recurso | Valor |
|---|---|
| SO | Linux |
| RAM | 4 GB |
| Privilegios | Sin `sudo` |
| Dependencia de TASK-001 | Monorepo funcional, PostgreSQL portable corriendo |
| Dependencia de TASK-002 | Núcleo de integridad numérica funcional |
| Herramientas disponibles | `node`, `pnpm`, `vitest`, `prisma` |

**Presupuesto de recursos adicional:** El bus en memoria no consume recursos significativos. La cola de eventos y el registro deben tener límites configurables para evitar crecimiento infinito (ej. máximo 10,000 eventos en memoria, máximo 1,000 en dead-letter queue).

## 9. Archivos involucrados (estructura exacta a generar)

```text
packages/core/
├── src/
│   ├── infrastructure/
│   │   └── events/
│   │       ├── event-bus.interface.ts          # interfaz abstracta
│   │       ├── in-memory-event-bus.ts          # implementación en memoria
│   │       ├── event-registry.ts               # registro de eventos publicados
│   │       ├── event-handler.ts                # tipos y utilidades para handlers
│   │       ├── errors/
│   │       │   ├── event-validation-error.ts
│   │       │   └── event-handler-error.ts
│   │       └── __tests__/
│   │           ├── in-memory-event-bus.spec.ts
│   │           ├── event-registry.spec.ts
│   │           └── integration.spec.ts         # prueba con múltiples módulos simulados
│   └── index.ts                                # exporta el bus
├── package.json                                # añade zod como dependencia
└── tsconfig.json

packages/contracts/
├── src/
│   └── events/
│       ├── base-event.ts                       # tipo base para todos los eventos
│       ├── schemas/
│       │   └── example-event.schema.ts         # ejemplo de esquema Zod
│       └── index.ts                            # exporta todos los eventos
├── package.json
└── tsconfig.json
```

**Prohibido crear en esta tarea:** módulos de negocio, lógica de dominio, endpoints HTTP, componentes UI, autenticación, auditoría (va en TASK-004).

## 10. Estándares aplicables

| Marco | Aplicación concreta |
|---|---|
| **ADR-001 — Regla 2** | Comunicación exclusiva por eventos de dominio |
| **ADR-001 — Regla 5** | Preparación para extracción (interfaz abstracta) |
| **SOLID — DIP** | Los módulos dependen de la interfaz `EventBus`, no de la implementación |
| **SOLID — OCP** | Nuevos eventos se añaden sin modificar el bus |
| **NIST SP 800-53 — AU-2** | Registro de eventos para auditoría |
| **ISO/IEC 27001:2022 — A.8.15** | Trazabilidad de eventos |
| **OWASP ASVS v4 — V1** | Arquitectura documentada y validada |

## 11. Prohibiciones (violación = tarea rechazada)

**Arquitectura**
1. 🚫 Lógica de negocio en CIG CORE. Solo infraestructura.
2. 🚫 Implementación concreta expuesta directamente. Solo la interfaz `EventBus`.
3. 🚫 Dependencias circulares entre paquetes.
4. 🚫 Módulos que se conozcan entre sí. Solo conocen los eventos de `packages/contracts`.

**Tipado y validación**
5. 🚫 Eventos sin esquema Zod. Todo evento debe validarse antes de publicarse.
6. 🚫 Uso de `any` o `unknown` sin refinamiento inmediato.
7. 🚫 Eventos mutables. Todo evento debe ser `readonly` o congelado.

**Resiliencia**
8. 🚫 Un handler que falla bloquea a los demás. Debe haber retry y dead-letter queue.
9. 🚫 Crecimiento infinito de la cola o el registro. Debe haber límites configurables.
10. 🚫 Pérdida de eventos sin registro. Todo evento publicado debe registrarse.

**Integración**
11. 🚫 Importar `@prisma/client` en el bus (la persistencia del registro va en TASK-004).
12. 🚫 Dependencias de red (HTTP, TCP, etc.). El bus es en memoria.
13. 🚫 Serialización/deserialización JSON en el bus en memoria (solo en la interfaz abstracta, para preparación de extracción).

**Pruebas**
14. 🚫 Pruebas que no fallen ante violaciones. Cada regla debe tener prueba positiva y negativa.
15. 🚫 Cobertura < 100% en ramas críticas (publicación, suscripción, manejo de errores).

## 12. Alcance

**Dentro:** interfaz abstracta `EventBus`, implementación en memoria, sistema de tipado con Zod, registro de eventos, manejo de errores, pruebas unitarias y de integración.

**Fuera:** persistencia del registro en BD (TASK-004), módulos de negocio, lógica de dominio, endpoints HTTP, componentes UI, autenticación, auditoría formal.

## 13. Cómo debe trabajar

### Fase 0 — Reconocimiento y contrato con TASK-001 y TASK-002
1. Verificar que `pnpm verify` de TASK-001 y TASK-002 está en verde.
2. Confirmar que `packages/core` y `packages/contracts` existen como workspaces y compilan.
3. Documentar en `docs/EVIDENCIA-TASK-003.md` §1 la versión exacta de `zod` a usar.

### Fase 1 — Interfaz abstracta `EventBus`
4. Definir `packages/core/src/infrastructure/events/event-bus.interface.ts`:
   ```typescript
   export interface EventBus {
     publish<TEvent extends BaseEvent>(event: TEvent): Promise<void>;
     subscribe<TEvent extends BaseEvent>(
       eventType: TEvent['type'],
       handler: EventHandler<TEvent>
     ): Promise<UnsubscribeFn>;
   }
   ```
   - `publish`: publica un evento, lo valida contra su esquema Zod, lo registra y lo distribuye a los suscriptores.
   - `subscribe`: registra un handler para un tipo de evento. Devuelve una función `unsubscribe`.
   - `BaseEvent`: tipo base con `type`, `payload`, `metadata` (timestamp, correlationId, causationId, userId).

### Fase 2 — Implementación en memoria `InMemoryEventBus`
5. Implementar `packages/core/src/infrastructure/events/in-memory-event-bus.ts`:
   - Cola de eventos en memoria (array con límite configurable, ej. 10,000).
   - Mapa de suscriptores por tipo de evento.
   - Publicación asíncrona (no bloquea al publicador).
   - Distribución a suscriptores en paralelo (Promise.allSettled).
   - Si un handler falla, retry con backoff exponencial (máximo 3 intentos).
   - Si persiste el error, mover a dead-letter queue (array con límite configurable, ej. 1,000).
   - Registro de eventos publicados (array con límite configurable, ej. 10,000).
   - Métodos adicionales: `getRegistry()`, `getDeadLetterQueue()`, `clearRegistry()`, `clearDeadLetterQueue()`.

### Fase 3 — Sistema de tipado con Zod
6. Definir `packages/contracts/src/events/base-event.ts`:
   ```typescript
   export interface BaseEvent<TType extends string = string, TPayload = unknown> {
     readonly type: TType;
     readonly payload: TPayload;
     readonly metadata: {
       readonly timestamp: string; // ISO 8601
       readonly correlationId: string;
       readonly causationId?: string;
       readonly userId?: string;
     };
   }
   ```
7. Crear esquemas Zod para eventos de ejemplo en `packages/contracts/src/events/schemas/`:
   - `example-event.schema.ts`: esquema Zod para un evento de ejemplo.
   - El esquema debe validar `type`, `payload` y `metadata`.
8. Crear un registry de esquemas en `packages/contracts/src/events/index.ts`:
   ```typescript
   export const eventSchemas = {
     'example.event': ExampleEventSchema,
   } as const;
   ```

### Fase 4 — Validación de eventos
9. En `InMemoryEventBus.publish`:
   - Buscar el esquema Zod correspondiente al `event.type` en `eventSchemas`.
   - Validar el evento contra el esquema.
   - Si la validación falla, lanzar `EventValidationError` con detalles.
   - Si pasa, registrar el evento y distribuirlo a los suscriptores.

### Fase 5 — Manejo de errores en handlers
10. En `InMemoryEventBus`, al distribuir un evento:
    - Ejecutar todos los handlers en paralelo con `Promise.allSettled`.
    - Si un handler falla:
      - Retry con backoff exponencial (100ms, 200ms, 400ms).
      - Si persiste el error, mover a dead-letter queue con: `event`, `error`, `retryCount`, `timestamp`.
      - Registrar el error en el log (sin secretos).
    - No bloquear al publicador ni a los demás handlers.

### Fase 6 — Registro de eventos
11. En `InMemoryEventBus.publish`, después de validar:
    - Añadir el evento al registro (array con límite configurable).
    - Si el registro excede el límite, eliminar los eventos más antiguos (FIFO).
    - El registro debe incluir: `event`, `publishedAt`, `subscriberCount`.

### Fase 7 — Errores de dominio
12. Implementar `EventValidationError` y `EventHandlerError` en `packages/core/src/infrastructure/events/errors/`:
    - `EventValidationError`: lanzado cuando un evento no pasa la validación Zod.
    - `EventHandlerError`: lanzado cuando un handler falla después de todos los retries.
    - Ambos deben heredar de `DomainError` de TASK-002.

### Fase 8 — Pruebas unitarias
13. `in-memory-event-bus.spec.ts`:
    - Publicación de evento válido → pasa.
    - Publicación de evento inválido → lanza `EventValidationError`.
    - Suscripción a evento → handler recibe el evento.
    - Desuscripción → handler no recibe más eventos.
    - Handler que falla → retry y dead-letter queue.
    - Límite de registro → eventos antiguos se eliminan.
    - Límite de dead-letter queue → eventos antiguos se eliminan.
    - Publicación asíncrona → no bloquea al publicador.

14. `event-registry.spec.ts`:
    - Registro de eventos → eventos se almacenan correctamente.
    - Límite de registro → eventos antiguos se eliminan.
    - Limpieza de registro → registro se vacía.

### Fase 9 — Pruebas de integración
15. `integration.spec.ts`:
    - Simular dos módulos (A y B) que se comunican mediante eventos.
    - Módulo A publica un evento.
    - Módulo B se suscribe al evento y lo recibe.
    - Verificar que el evento se registra.
    - Verificar que si el handler de B falla, el evento va a dead-letter queue.
    - Verificar que el bus puede reemplazarse por otra implementación (ej. mock) sin cambiar el código de los módulos.

### Fase 10 — API pública del paquete
16. `packages/core/src/index.ts` exporta:
    - `EventBus` (interfaz)
    - `InMemoryEventBus` (implementación)
    - `BaseEvent` (tipo)
    - `EventValidationError`, `EventHandlerError` (errores)
    - Factory function `createEventBus(): EventBus` (para inyección de dependencias).

### Fase 11 — Integración con TASK-001 y TASK-002
17. Verificar que el bus no rompe `pnpm verify` de TASK-001.
18. Verificar que el bus no usa Objetos de Valor de TASK-002 (no debe haber dependencias circulares).
19. Documentar en `docs/EVIDENCIA-TASK-003.md` §2 que el bus es independiente del núcleo numérico.

### Fase 12 — Verificación y empaquetado
20. Ejecutar `pnpm verify` en la raíz: debe pasar.
21. Ejecutar `pnpm --filter @cig/core test:coverage`: debe reportar ≥ 100% en ramas críticas.
22. Actualizar `docs/EVIDENCIA-TASK-003.md` con salidas reales de todos los comandos.
23. Generar `CIG-ONE-TASK-003.zip` excluyendo `node_modules`, `tools/postgres`, `tools/pgdata`, `.env`, `coverage/`.

## 14. Entregables en `.zip`

**Archivo:** `CIG-ONE-TASK-003.zip`

| # | Entregable | Criterio |
|---|---|---|
| 1 | Interfaz abstracta `EventBus` | Tipada, documentada |
| 2 | Implementación `InMemoryEventBus` | Funcional, con retry y dead-letter queue |
| 3 | Sistema de tipado con Zod | Esquemas validados |
| 4 | Registro de eventos | Con límites configurables |
| 5 | Manejo de errores | Retry + dead-letter queue |
| 6 | Pruebas unitarias | 100% cobertura en ramas críticas |
| 7 | Pruebas de integración | Simulación de módulos comunicándose |
| 8 | API pública en `packages/core/src/index.ts` | Solo lo listado en §16 |
| 9 | `docs/EVIDENCIA-TASK-003.md` | Salidas reales de comandos |
| 10 | `INFORME-FINAL.md` | Qué se hizo, desviaciones, bloqueos |
| 11 | Encabezados de copyright | En el 100% de archivos fuente |

## 15. Criterios de aceptación (Definition of Done)

Cada punto se demuestra con salida de comando en `EVIDENCIA-TASK-003.md`. **Sin evidencia, no está hecho.**

- [ ] `pnpm --filter @cig/core test` termina en 0.
- [ ] `pnpm --filter @cig/core test:coverage` reporta ≥ 100% en ramas críticas.
- [ ] `grep -rn "any\|unknown" packages/core/src/infrastructure/events/` no devuelve coincidencias sin justificación.
- [ ] La interfaz `EventBus` es implementable por otras clases (ej. mock en pruebas).
- [ ] Los eventos se validan contra esquemas Zod antes de publicarse.
- [ ] Los handlers que fallan van a dead-letter queue después de retries.
- [ ] El registro de eventos tiene límite configurable y no crece infinitamente.
- [ ] `pnpm verify` en la raíz sigue en verde (TASK-001 y TASK-002 no se rompieron).
- [ ] `dependency-cruiser` no reporta nuevas violaciones.
- [ ] `gitleaks` sin hallazgos.
- [ ] El ZIP se extrae en directorio limpio y todas las pruebas pasan.

## 16. Qué NO debe hacer (conducta)

- **No improvisar lógica de negocio.** El bus es infraestructura pura.
- **No relajar una prohibición porque "es más cómodo".** La prohibición es el entregable.
- **No añadir métodos de conveniencia no especificados** (ej. `publishAndWait`, `subscribeOnce`). Cada método público debe estar justificado en esta tarea.
- **No tocar TASK-001 ni TASK-002.** Si algo estorba, se reporta; no se modifica.
- **No simular éxito.** Prohibido `|| true`, `--force`, `--no-verify`, o desactivar reglas.
- **No ocultar errores.** Un fallo documentado vale más que un éxito falso.
- **No implementar persistencia en BD.** El registro es en memoria; la persistencia va en TASK-004.

## 17. Protocolo de bloqueo

Si algo es inviable:
1. Detener esa fase.
2. Registrar en `INFORME-FINAL.md`: qué se intentó, comando exacto, error literal, causa raíz, impacto, **alternativa propuesta**.
3. Continuar con fases independientes.
4. Marcar la tarea como **PARCIAL — BLOQUEADA**, nunca como completada.

## 18. Trazabilidad

| Requisito | Control que lo garantiza | Evidencia |
|---|---|---|
| ADR-001 R2 — comunicación por eventos | Interfaz `EventBus` | Pruebas de integración |
| ADR-001 R5 — preparación para extracción | Interfaz abstracta | Mock en pruebas |
| NIST AU-2 — registro de eventos | `EventRegistry` | Pruebas de registro |
| ISO 27001 A.8.15 — trazabilidad | Metadata en eventos | Pruebas de metadata |
| SOLID DIP — dependencia de abstracción | Módulos usan `EventBus` | `grep` de imports |
| SOLID OCP — extensión sin modificación | Nuevos eventos sin cambiar bus | Pruebas de extensión |

---

**Fin de TASK-003.**

---

**Nota importante:** El bus de eventos es el **habilitador crítico** de la arquitectura modular. Sin él, los módulos no pueden comunicarse sin acoplarse. Con él, los módulos pueden evolucionar independientemente y extraerse cuando sea necesario.
