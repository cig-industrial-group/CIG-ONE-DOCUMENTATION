## 📋 TASK-006 — BLUEPRINT: Especificación de CIG-MANUFACTURING (MVP)

> **Documento de tarea autónoma.** Esta tarea es de **definición y diseño**, no de desarrollo. El agente debe generar especificaciones detalladas, no código implementable.

### 1. Identificación
| Campo | Valor |
|---|---|
| **Número de tarea** | TASK-006 |
| **Título** | Blueprint de CIG-MANUFACTURING: Definición de Módulo MVP |
| **Proyecto** | CIG ONE — CABALLERO INDUSTRIAL GROUP |
| **Titular** | Emmanuel Caballero de la Rosa |
| **Dependencias** | TASK-001 a TASK-005 completadas y verificadas |
| **Bloquea a** | Fase 2 (Implementación real de CIG-MANUFACTURING) |
| **Prioridad** | CRÍTICA — Habilitador de la siguiente fase |
| **Documentos rectores** | `01-VISION.md`, `02-MISION.md`, `03-INFORMACION-GENERAL.md`, `COPYRIGHT.md`, `DEVELOPER.md`, ADR-001, ADR-002 |

### 2. Contexto
CIG-MANUFACTURING es el **primer módulo de negocio** del ecosistema CIG ONE. Su responsabilidad es gestionar las operaciones productivas: órdenes de producción, consumo de materiales, registros de operaciones y resultados. 

Antes de escribir una sola línea de código, debemos definir con precisión:
- **Límites del módulo:** qué es responsabilidad de CIG-MANUFACTURING y qué NO lo es.
- **Entidades de dominio:** qué conceptos representan el negocio (OrdenProduccion, Operacion, ConsumoMaterial, etc.).
- **Casos de uso:** qué operaciones puede realizar un usuario.
- **Contratos:** qué API expone al frontend y qué eventos publica/consume.
- **Integraciones:** cómo se comunica con otros módulos (CIG-INVENTORY, CIG-IQC, etc.) mediante el Bus de Eventos de TASK-003.
- **Reglas de negocio:** invariantes que deben cumplirse siempre (ej. "no se puede iniciar una orden de producción si no hay materiales disponibles").

### 3. Visión
Que CIG-MANUFACTURING sea un módulo **autocontenido, desacoplado y preparado para extracción**, que cumpla con el principio de "Modularidad Real" del ADR-001, y que pueda evolucionar independientemente sin afectar a los demás módulos.

### 4. Meta
Generar una especificación técnica detallada (Blueprint) que sirva como **contrato de diseño** para la implementación en Fase 2, eliminando ambigüedades y reduciendo el riesgo de deuda técnica.

### 5. Objetivo
Definir y documentar:
- Límites del módulo (qué hace y qué NO hace).
- Entidades de dominio con sus atributos y validaciones.
- Casos de uso principales con precondiciones y postcondiciones.
- Contratos de API (endpoints, DTOs, esquemas Zod).
- Eventos de dominio publicados y consumidos.
- Integraciones con otros módulos (CIG-INVENTORY, CIG-IQC, CIG-SUPPLY).
- Reglas de negocio invariantes.
- Estrategia de pruebas (unitarias, integración, E2E).

### 6. Rol
**Arquitecto de Dominio Sénior** con especialidad en manufactura industrial, DDD (Domain-Driven Design) y diseño de sistemas modulares.

### 7. Misión
Diseñar la especificación de CIG-MANUFACTURING de manera que cualquier desarrollador (humano o agente) pueda implementarla en Fase 2 sin necesidad de reinterpretación, y que el módulo sea **extraíble a microservicio** cuando el negocio lo justifique.

### 8. Entorno de ejecución
Esta tarea es de **diseño y documentación**, no de desarrollo. El agente debe:
- Investigar las mejores prácticas de manufactura industrial (ISO 9001, Lean Manufacturing).
- Analizar los requisitos de CIG ONE (visión, misión, principios).
- Generar documentos de especificación en formato Markdown.
- **NO escribir código implementable** (eso va en Fase 2).

### 9. Archivos a generar (Estructura exacta)

```text
docs/modules/manufacturing/
├── 00-RESUMEN.md                    # Visión general del módulo
├── 01-LIMITES.md                    # Qué hace y qué NO hace
├── 02-ENTIDADES.md                  # Entidades de dominio con atributos
├── 03-CASOS-DE-USO.md               # Operaciones principales
├── 04-CONTRATOS-API.md              # Endpoints y DTOs
├── 05-EVENTOS.md                    # Eventos publicados y consumidos
├── 06-INTEGRACIONES.md              # Comunicación con otros módulos
├── 07-REGLAS-DE-NEGOCIO.md          # Invariantes y validaciones
├── 08-ESTRATEGIA-DE-PRUEBAS.md      # Plan de pruebas
└── 09-ROADMAP.md                    # Evolución futura del módulo
```

### 10. Estándares aplicables
| Marco | Aplicación concreta |
|---|---|
| **ADR-001** | Módulos autocontenidos, comunicación por eventos, preparación para extracción |
| **ISO 9001** | Trazabilidad de producción, control de calidad, registros auditables |
| **DDD** | Entidades, Value Objects, Agregados, Eventos de Dominio |
| **OWASP ASVS** | Validación de entrada, control de acceso |

### 11. Prohibiciones (violación = tarea rechazada)
1. 🚫 **PROHIBIDO** escribir código implementable (TypeScript, Prisma schemas, etc.). Solo especificaciones en Markdown.
2. 🚫 **PROHIBIDO** asumir integraciones con módulos que aún no están definidos (CIG-IQC, CIG-SUPPLY). Solo se pueden referenciar los eventos genéricos del Bus de TASK-003.
3. 🚫 **PROHIBIDO** omitir la estrategia de pruebas. Cada caso de uso debe tener al menos una prueba propuesta.
4. 🚫 **PROHIBIDO** definir reglas de negocio ambiguas. Cada invariante debe ser verificable.
5. 🚫 **PROHIBIDO** mezclar responsabilidades de otros módulos (ej. CIG-MANUFACTURING no gestiona inventarios, solo consume materiales).

### 12. Alcance
**Dentro:** Especificación completa de CIG-MANUFACTURING como módulo independiente.
**Fuera:** Implementación real, integración con otros módulos no definidos, despliegue.

### 13. Cómo debe trabajar
**Fase 1: Investigación y Contexto**
- Revisar `01-VISION.md`, `02-MISION.md`, `03-INFORMACION-GENERAL.md`.
- Investigar estándares de manufactura industrial (ISO 9001, Lean Manufacturing).
- Analizar los módulos existentes en el proyecto anterior (CIG-MANUFACTURING del repositorio `cig-industrial-group/CIG-MANUFACTURING`) para identificar lecciones aprendidas.

**Fase 2: Definición de Límites**
- Documentar qué es responsabilidad de CIG-MANUFACTURING (ej. órdenes de producción, operaciones, consumo de materiales).
- Documentar qué NO es responsabilidad (ej. gestión de inventarios, inspección de calidad, abastecimiento).
- Definir los límites claros con otros módulos.

**Fase 3: Entidades de Dominio**
- Identificar las entidades principales (ej. `OrdenProduccion`, `Operacion`, `ConsumoMaterial`, `ResultadoProduccion`).
- Definir atributos, validaciones y relaciones.
- Identificar Value Objects (ej. `CantidadProducida`, `TiempoOperacion`).

**Fase 4: Casos de Uso**
- Listar los casos de uso principales (ej. "Crear Orden de Producción", "Registrar Operación", "Consumir Material").
- Para cada caso de uso: precondiciones, pasos, postcondiciones, eventos emitidos.

**Fase 5: Contratos de API**
- Definir los endpoints que expondrá el módulo (ej. `POST /manufacturing/orders`, `GET /manufacturing/orders/:id`).
- Definir los DTOs (Data Transfer Objects) con esquemas Zod.
- Definir las respuestas de error.

**Fase 6: Eventos de Dominio**
- Listar los eventos que el módulo publicará (ej. `OrdenProduccionCreada`, `MaterialConsumido`).
- Listar los eventos que el módulo consumirá (ej. `MaterialLiberado` de CIG-IQC, `StockActualizado` de CIG-INVENTORY).
- Definir la estructura de cada evento (payload, metadata).

**Fase 7: Integraciones**
- Documentar cómo se comunica con CIG-INVENTORY (consumo de materiales).
- Documentar cómo se comunica con CIG-IQC (liberación de materiales).
- Documentar cómo se comunica con CIG-SUPPLY (solicitud de abastecimiento).
- Todas las comunicaciones deben pasar por el Bus de Eventos de TASK-003.

**Fase 8: Reglas de Negocio**
- Listar las invariantes del módulo (ej. "No se puede iniciar una orden de producción si no hay materiales disponibles").
- Definir cómo se validan estas reglas (en el dominio, no en la BD).

**Fase 9: Estrategia de Pruebas**
- Definir pruebas unitarias para cada entidad y caso de uso.
- Definir pruebas de integración con el Bus de Eventos.
- Definir pruebas E2E para flujos críticos.

**Fase 10: Documentación y Entrega**
- Generar todos los archivos en `docs/modules/manufacturing/`.
- Crear un `00-RESUMEN.md` que enlace a todos los demás documentos.
- Empaquetar en `CIG-ONE-TASK-006.zip`.

### 14. Entregables en `.zip`
**Archivo:** `CIG-ONE-TASK-006.zip`
1. Todos los documentos en `docs/modules/manufacturing/` (10 archivos).
2. `00-RESUMEN.md` con enlaces a todos los demás.
3. `INFORME-FINAL.md` con decisiones tomadas y alternativas descartadas.

### 15. Criterios de aceptación (Definition of Done)
- [ ] Todos los documentos están generados y son coherentes entre sí.
- [ ] Los límites del módulo están claramente definidos.
- [ ] Las entidades de dominio tienen atributos y validaciones explícitas.
- [ ] Los casos de uso tienen precondiciones, pasos y postcondiciones.
- [ ] Los contratos de API tienen DTOs con esquemas Zod.
- [ ] Los eventos de dominio tienen estructura definida.
- [ ] Las integraciones con otros módulos están documentadas.
- [ ] Las reglas de negocio son verificables.
- [ ] La estrategia de pruebas cubre todos los casos de uso.
- [ ] El Blueprint es suficiente para que un desarrollador implemente el módulo sin reinterpretación.

### 16. Qué NO debe hacer (Conducta)
- No escribir código implementable.
- No asumir integraciones con módulos no definidos.
- No omitir la estrategia de pruebas.
- No definir reglas de negocio ambiguas.
- No mezclar responsabilidades de otros módulos.

### 17. Protocolo de bloqueo
Si hay ambigüedad en los requisitos de negocio:
1. Detener la fase.
2. Documentar la ambigüedad en `INFORME-FINAL.md`.
3. Proponer alternativas con pros y contras.
4. Marcar la tarea como **PARCIAL — BLOQUEADA**.

### 18. Trazabilidad
| Requisito | Control | Evidencia |
|---|---|---|
| ADR-001 R1 — Módulos autocontenidos | Límites claros en `01-LIMITES.md` | Revisión de documento |
| ADR-001 R2 — Comunicación por eventos | Eventos definidos en `05-EVENTOS.md` | Revisión de documento |
| ISO 9001 — Trazabilidad | Reglas de negocio en `07-REGLAS-DE-NEGOCIO.md` | Revisión de documento |
| DDD — Entidades y Value Objects | Definición en `02-ENTIDADES.md` | Revisión de documento |

---

## 🚀 SIGUIENTE PASO

Con **TASK-006** definida como Blueprint (especificación sin desarrollo), la **TASK-007** será la **Estrategia de CI/CD Hardening** (también como Blueprint, no como configuración real).

Una vez que aprobemos TASK-006 y TASK-007, la **Fase 1 estará completa** y podremos pasar a la Fase 2, donde el agente implementará CIG-MANUFACTURING siguiendo el Blueprint que generemos.

**¿Procedemos a generar la TASK-007: Blueprint de CI/CD Hardening?**