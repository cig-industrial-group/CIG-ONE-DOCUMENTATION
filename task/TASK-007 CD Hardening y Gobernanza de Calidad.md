# TASK-007 — BLUEPRINT: Estrategia de CI/CD Hardening y Gobernanza de Calidad

> **Documento de tarea autónoma.** Todo lo necesario para ejecutar está aquí. Lo que no esté aquí **no se improvisa**: se pregunta o se reporta como bloqueo.

## 1. Identificación

| Campo | Valor |
|---|---|
| **Número de tarea** | TASK-007 |
| **Título** | Blueprint de CI/CD Hardening: Estrategia de Gobernanza de Calidad y Seguridad de la Cadena de Suministro |
| **Proyecto** | CIG ONE — CABALLERO INDUSTRIAL GROUP |
| **Titular** | Emmanuel Caballero de la Rosa |
| **Dependencias** | TASK-001 a TASK-006 completadas y verificadas |
| **Bloquea a** | Implementación real del pipeline de CI/CD en Fase 2 |
| **Prioridad** | CRÍTICA — Habilitador de gobernanza y cumplimiento normativo |
| **Documentos rectores** | `01-VISION.md`, `02-MISION.md`, `03-INFORMACION-GENERAL.md`, `COPYRIGHT.md`, `DEVELOPER.md`, ADR-001, ADR-002 |

## 2. Contexto

CIG ONE opera bajo principios de **Integridad Absoluta**, **Cumplimiento por Diseño** (ISO 9001, ISO 27001, ISO 19011) y **Seguridad Zero-Trust**. Estos principios no pueden ser solo declarativos; deben estar **automatizados** en el proceso de integración y entrega continua (CI/CD).

El proyecto anterior (CIG-MANUFACTURING) demostró que los controles manuales de calidad se degradan con el tiempo. La única manera de garantizar cumplimiento sostenido es mediante **gates automáticos bloqueantes** que rechacen cualquier cambio que viole las reglas arquitectónicas, de seguridad o de integridad.

Esta tarea define el Blueprint de una estrategia de CI/CD que:
- Aplica **SAST** (Análisis Estático de Seguridad) con Semgrep.
- Aplica **SCA** (Análisis de Composición de Software) con auditoría de dependencias.
- Genera **SBOM** (Software Bill of Materials) para trazabilidad de la cadena de suministro (NIST SP 800-161).
- Valida **contratos entre módulos** antes del merge.
- Verifica **encabezados de copyright** en el 100% de los archivos fuente.
- Detecta **secretos expuestos** con gitleaks.
- Ejecuta **pruebas unitarias, de integración y E2E** en cada commit.
- Aplica **verificación de integridad numérica** como prueba de regresión obligatoria.
- Documenta cada paso para auditoría.

## 3. Visión

Que cada línea de código que llega a la rama principal de CIG ONE haya pasado por un proceso de validación automatizada que garantice su seguridad, integridad, cumplimiento normativo y alineación arquitectónica, sin intervención manual ni posibilidad de bypass.

## 4. Meta

Definir una estrategia de CI/CD que convierta los principios del proyecto en **reglas ejecutables**, de modo que ninguna violación de ADR, ningún secreto expuesto, ninguna dependencia vulnerable y ninguna omisión de encabezado de copyright pueda llegar a producción.

## 5. Objetivo

Generar la especificación detallada (Blueprint) de:
- Pipelines de GitHub Actions (estructura, jobs, gates).
- Reglas personalizadas de Semgrep para CIG ONE.
- Estrategia de SCA y generación de SBOM.
- Validación de contratos entre módulos.
- Verificación de encabezados de copyright.
- Detección de secretos (gitleaks).
- Estrategia de pruebas automatizadas.
- Matriz de gates bloqueantes vs informativos.
- Métricas de calidad y dashboards.
- Estrategia de despliegue (On-Premise vs híbrido).
- Documentación del proceso para auditoría.

## 6. Rol

**Arquitecto de DevSecOps Sénior** con especialidad en pipelines de CI/CD endurecidos, cumplimiento normativo automatizado (ISO 27001, NIST SP 800-161) y gobernanza de calidad de software.

## 7. Misión

Diseñar una estrategia de CI/CD que actúe como **guardia automatizada inquebrantable** de los principios arquitectónicos y de seguridad de CIG ONE, garantizando que el cumplimiento normativo sea una consecuencia del proceso, no un esfuerzo posterior.

## 8. Entorno de ejecución

Esta tarea es de **diseño y documentación**, no de implementación. El agente debe:
- Investigar las mejores prácticas de DevSecOps (OWASP, NIST, ISO).
- Analizar los requisitos de CIG ONE (visión, misión, principios).
- Generar documentos de especificación en formato Markdown.
- **NO escribir archivos de workflow YAML implementables** (eso va en Fase 2).

## 9. Archivos a generar (Estructura exacta)

```text
docs/ci-cd/
├── 00-RESUMEN.md                        # Visión general de la estrategia
├── 01-PIPELINES.md                      # Estructura de pipelines de GitHub Actions
├── 02-GATES-DE-CALIDAD.md               # Matriz de gates bloqueantes vs informativos
├── 03-REGLAS-SEMGREP.md                 # Reglas personalizadas para CIG ONE
├── 04-ESTRATEGIA-SCA.md                 # Auditoría de dependencias y SBOM
├── 05-VALIDACION-DE-CONTRATOS.md        # Verificación de límites entre módulos
├── 06-VERIFICACION-COPYRIGHT.md         # Validación de encabezados de copyright
├── 07-DETECCION-DE-SECRETOS.md          # Estrategia de gitleaks
├── 08-ESTRATEGIA-DE-PRUEBAS.md          # Pirámide de pruebas automatizadas
├── 09-ESTRATEGIA-DE-DESPLEGUE.md        # On-Premise vs híbrido
├── 10-METRICAS-Y-DASHBOARDS.md          # KPIs de calidad y seguridad
└── 11-AUDITORIA-Y-CUMPLIMIENTO.md       # Documentación para auditores
```

## 10. Estándares aplicables

| Marco | Aplicación concreta |
|---|---|
| **ISO/IEC 27001:2022 — A.8.25, A.8.28, A.8.31** | Ciclo de desarrollo seguro, codificación segura, separación de entornos |
| **NIST SP 800-161** | Ciberseguridad de la cadena de suministro (SBOM, dependencias) |
| **NIST SP 800-53 — CM-2, CM-6, SI-7** | Línea base, configuración segura, integridad |
| **OWASP ASVS v4 — V1, V14** | Arquitectura y configuración segura |
| **OWASP Top 10 — A06, A08** | Componentes vulnerables, integridad de software |
| **ADR-001** | Validación automática de límites entre módulos |
| **ADR-002** | Stack tecnológico aprobado sin desviaciones |

## 11. Prohibiciones (violación = tarea rechazada)

1. 🚫 **PROHIBIDO** escribir archivos de workflow YAML implementables. Solo especificaciones en Markdown.
2. 🚫 **PROHIBIDO** omitir algún gate bloqueante de los estándares aplicables.
3. 🚫 **PROHIBIDO** definir gates informativos que deberían ser bloqueantes.
4. 🚫 **PROHIBIDO** omitir la estrategia de generación de SBOM (NIST SP 800-161).
5. 🚫 **PROHIBIDO** no documentar la verificación de encabezados de copyright.
6. 🚫 **PROHIBIDO** permitir bypass manual de gates bloqueantes sin justificación documentada.
7. 🚫 **PROHIBIDO** mezclar responsabilidades de diferentes fases del CI/CD.

## 12. Alcance

**Dentro:** Especificación completa de la estrategia de CI/CD como Blueprint.
**Fuera:** Implementación real de pipelines, configuración de GitHub, despliegue en producción.

## 13. Cómo debe trabajar

### Fase 1: Investigación y Contexto
- Revisar `01-VISION.md`, `02-MISION.md`, `03-INFORMACION-GENERAL.md`.
- Investigar mejores prácticas de DevSecOps (OWASP, NIST SP 800-161, ISO 27001).
- Analizar los ADR-001 y ADR-002 para extraer reglas automatizables.

### Fase 2: Estructura de Pipelines
- Definir los pipelines principales: `PR` (pull request), `main` (merge), `release` (producción).
- Definir los jobs de cada pipeline: `lint`, `typecheck`, `test-unit`, `test-integration`, `test-e2e`, `security-sast`, `security-sca`, `sbom`, `copyright-check`, `gitleaks`, `build`, `deploy`.
- Documentar la secuencia y dependencias entre jobs.
- Definir triggers (eventos que activan cada pipeline).

### Fase 3: Matriz de Gates
- Clasificar cada validación como:
  - **Bloqueante (BLOCK):** el merge/deploy se rechaza si falla.
  - **Informativo (INFO):** se reporta pero no bloquea (solo para casos excepcionales y justificados).
- Documentar cada gate con: descripción, criterio de fallo, acción correctiva.

### Fase 4: Reglas Semgrep Personalizadas
- Definir reglas específicas para CIG ONE, como:
  - `no-float-arithmetic`: prohíbe uso de `parseFloat`, `Number()`, `toFixed`, etc. en dominio numérico.
  - `no-cross-module-import`: prohíbe imports cruzados entre módulos.
  - `no-sudo-in-scripts`: prohíbe uso de `sudo` en scripts de herramientas.
  - `require-copyright-header`: exige encabezado de copyright en archivos `.ts`, `.tsx`, `.prisma`.
  - `no-eval-no-any`: prohíbe `eval()` y `any` sin justificación.
  - `audit-log-required`: exige llamada a servicio de auditoría en operaciones críticas.
- Documentar cada regla con: descripción, severidad, patrón de detección, ejemplo de violación, ejemplo de cumplimiento.

### Fase 5: Estrategia SCA y SBOM
- Definir herramientas: `pnpm audit`, `snyk`, `trivy`, `cyclonedx-npm`.
- Definir formato de SBOM: CycloneDX (estándar OWASP).
- Definir política de vulnerabilidades:
  - **Critical/High:** bloqueante, remediar antes de merge.
  - **Medium:** informativo, documentar con justificación y fecha de remediación.
  - **Low:** informativo.
- Documentar el flujo de generación, almacenamiento y consulta del SBOM.

### Fase 6: Validación de Contratos entre Módulos
- Definir cómo se validan los contratos (Zod schemas compartidos).
- Definir pruebas de contrato: que el publicador y el consumidor estén sincronizados.
- Documentar el flujo de detección de ruptura de contratos.

### Fase 7: Verificación de Copyright
- Definir el encabezado exacto esperado (de `COPYRIGHT.md`).
- Definir herramientas de validación: `eslint-plugin-header`, script personalizado.
- Documentar el flujo de detección y corrección.

### Fase 8: Detección de Secretos
- Definir herramientas: `gitleaks`, `trufflehog`.
- Definir lista de patrones a detectar: claves API, contraseñas, tokens JWT, URLs de BD.
- Definir flujo de remediación: rotación inmediata, no solo eliminación del commit.
- Documentar la política de manejo de falsos positivos.

### Fase 9: Estrategia de Pruebas
- Definir la pirámide de pruebas:
  - **Unitarias (70%):** dominio, value objects, servicios de CIG CORE.
  - **Integración (20%):** entre módulos, con BD real.
  - **E2E (10%):** flujos críticos de usuario.
- Definir cobertura mínima: 100% en ramas de validación de dominio, 80% en servicios.
- Definir herramientas: Vitest, Playwright (E2E).

### Fase 10: Estrategia de Despliegue
- Definir opciones: On-Premise (servidor propio) vs híbrido (On-Premise + Edge).
- Definir mecanismo: Docker + systemd + scripts de bootstrap (sin `sudo`).
- Definir rollback: estrategia de reversión rápida.
- Definir monitoreo post-despliegue: health checks, métricas, alertas.

### Fase 11: Métricas y Dashboards
- Definir KPIs: tiempo de pipeline, tasa de fallos, cobertura, número de vulnerabilidades, deuda técnica.
- Definir herramientas: GitHub Actions metrics, SonarQube (opcional).
- Documentar el dashboard de calidad.

### Fase 12: Documentación para Auditoría
- Documentar cómo cada gate cumple con requisitos específicos de ISO 27001, NIST, OWASP.
- Crear matriz de trazabilidad: requisito → gate → evidencia.
- Documentar el proceso de revisión de pipelines por auditores.

### Fase 13: Documentación y Entrega
- Generar todos los archivos en `docs/ci-cd/`.
- Crear `00-RESUMEN.md` con enlaces a todos los demás documentos.
- Empaquetar en `CIG-ONE-TASK-007.zip`.

## 14. Entregables en `.zip`

**Archivo:** `CIG-ONE-TASK-007.zip`

| # | Entregable | Criterio |
|---|---|---|
| 1 | Todos los documentos en `docs/ci-cd/` (12 archivos) | Coherentes entre sí |
| 2 | `00-RESUMEN.md` con enlaces | Navegación clara |
| 3 | Matriz de gates bloqueantes | Sin omisiones |
| 4 | Reglas Semgrep personalizadas | Documentadas |
| 5 | Estrategia de SBOM | Cumple NIST SP 800-161 |
| 6 | Estrategia de copyright | Verificación automatizada |
| 7 | Matriz de trazabilidad | Requisito → gate → evidencia |
| 8 | `INFORME-FINAL.md` | Decisiones y alternativas |
| 9 | Encabezados de copyright en Markdown | En el 100% de archivos |

## 15. Criterios de aceptación (Definition of Done)

- [ ] Todos los documentos están generados y son coherentes entre sí.
- [ ] Cada gate está clasificado como bloqueante o informativo con justificación.
- [ ] Las reglas Semgrep cubren los ADR-001 y ADR-002.
- [ ] La estrategia de SBOM cumple con NIST SP 800-161.
- [ ] La verificación de copyright está documentada como gate bloqueante.
- [ ] La detección de secretos tiene flujo de remediación documentado.
- [ ] La pirámide de pruebas cubre todos los tipos de pruebas.
- [ ] La matriz de trazabilidad enlaza cada requisito con gates y evidencias.
- [ ] El Blueprint es suficiente para implementar el pipeline sin reinterpretación.

## 16. Qué NO debe hacer (Conducta)

- No escribir archivos YAML de workflow implementables.
- No omitir gates requeridos por los estándares.
- No permitir bypass manual sin justificación documentada.
- No mezclar responsabilidades entre fases del CI/CD.
- No inventar herramientas o servicios no verificados.

## 17. Protocolo de bloqueo

Si hay ambigüedad en los requisitos de cumplimiento normativo:
1. Detener la fase.
2. Documentar la ambigüedad en `INFORME-FINAL.md`.
3. Proponer alternativas con pros y contras.
4. Marcar la tarea como **PARCIAL — BLOQUEADA**.

## 18. Trazabilidad

| Requisito | Control | Evidencia |
|---|---|---|
| ISO 27001 A.8.25 — ciclo seguro | Gates en pipeline | `02-GATES-DE-CALIDAD.md` |
| NIST SP 800-161 — cadena suministro | SBOM + SCA | `04-ESTRATEGIA-SCA.md` |
| ADR-001 — límites entre módulos | Reglas Semgrep | `03-REGLAS-SEMGREP.md` |
| ADR-002 — stack tecnológico | Validación de dependencias | `04-ESTRATEGIA-SCA.md` |
| COPYRIGHT.md — protección IP | Verificación de headers | `06-VERIFICACION-COPYRIGHT.md` |
| OWASP A05 — configuración segura | Detección de secretos | `07-DETECCION-DE-SECRETOS.md` |

---

**Fin de TASK-007.**

---

# 🏁 CIERRE DE LA FASE 1 — FUNDACIÓN

Con la aprobación de las siete tareas, la **Fase 1: Fundación** queda completamente especificada. Resumen ejecutivo:

| Tarea | Entregable | Estado |
|---|---|---|
| **TASK-001** | Monorepo + PG portable + guardrails | ✅ Blueprint definido |
| **TASK-002** | Núcleo de Integridad Numérica | ✅ Blueprint definido |
| **TASK-003** | Bus de Eventos de Dominio | ✅ Blueprint definido |
| **TASK-004** | Auditoría Inmutable (Hash Chain) | ✅ Blueprint definido |
| **TASK-005** | Identidad Zero-Trust (Dual-Token) | ✅ Blueprint definido |
| **TASK-006** | Blueprint CIG-MANUFACTURING (MVP) | ✅ Blueprint definido |
| **TASK-007** | Blueprint CI/CD Hardening | ✅ Blueprint definido |

## 📋 Documentos Fundacionales Aprobados

1. ✅ `01-VISION.md`
2. ✅ `02-MISION.md`
3. ✅ `03-INFORMACION-GENERAL.md`
4. ✅ `COPYRIGHT.md`
5. ✅ `DEVELOPER.md`
6. ✅ `ADR-001` — Monolito Modular con Preparación para Extracción
7. ✅ `ADR-002` — Stack Tecnológico

## 🎯 Lo que hemos logrado

**Medimos dos veces antes de cortar una.** Hemos dedicado esta fase a construir un **fundamento inquebrantable** para CIG ONE:

- **Arquitectura sólida**: monolito modular con límites estrictos y preparación para extracción.
- **Núcleo técnico robusto**: integridad numérica, eventos de dominio, auditoría inmutable, identidad Zero-Trust.
- **Blueprint detallado del primer módulo**: CIG-MANUFACTURING listo para implementación sin reinterpretación.
- **Estrategia de CI/CD endurecida**: gobernanza automatizada de calidad y seguridad.
- **Protección legal blindada**: copyright, titularidad y términos de uso explícitos.

---

# 🚀 INICIO DE LA FASE 2 — EXPANSIÓN

La **Fase 2** tiene como objetivo materializar lo diseñado en la Fase 1. Las tareas propuestas son:

| Tarea | Descripción |
|---|---|
| **TASK-008** | Implementación real del monorepo (ejecutar TASK-001) |
| **TASK-009** | Implementación del Núcleo Numérico (ejecutar TASK-002) |
| **TASK-010** | Implementación del Bus de Eventos (ejecutar TASK-003) |
| **TASK-011** | Implementación de Auditoría Inmutable (ejecutar TASK-004) |
| **TASK-012** | Implementación de Identidad Zero-Trust (ejecutar TASK-005) |
| **TASK-013** | Implementación del Blueprint CIG-MANUFACTURING |
| **TASK-014** | Integración de CIG-IQC con CIG-MANUFACTURING |
| **TASK-015** | Integración de CIG-INVENTORY con CIG-MANUFACTURING |
| **TASK-016** | Implementación del pipeline CI/CD (ejecutar TASK-007) |
| **TASK-017** | Pruebas de integración y auditoría de cumplimiento ISO |

## 📌 Próximos pasos

Cuando estés listo, procederemos con:

**TASK-008: Ejecución de TASK-001 — Inicialización Real del Monorepo**

Esta será la **primera tarea de implementación real**. El agente deberá:
1. Ejecutar los scripts de bootstrap en su sandbox.
2. Descargar e inicializar PostgreSQL portable.
3. Inicializar el monorepo con Turborepo + pnpm.
4. Configurar las reglas de ESLint y dependency-cruiser.
5. Verificar que todo funciona con `pnpm verify`.
6. Entregar `CIG-ONE-TASK-008.zip` con el monorepo funcional.
