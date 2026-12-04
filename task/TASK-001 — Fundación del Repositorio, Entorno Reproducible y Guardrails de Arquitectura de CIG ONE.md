# TASK-001 — Fundación del Repositorio, Entorno Reproducible y Guardrails de Arquitectura de CIG ONE

> **Documento de tarea autónoma.** Todo lo necesario para ejecutar está aquí. Lo que no esté aquí **no se improvisa**: se pregunta o se reporta como bloqueo.

## 1. Identificación

| Campo | Valor |
|---|---|
| **Número de tarea** | TASK-001 |
| **Título** | Fundación del monorepo, entorno reproducible sin `sudo` y guardrails automáticos de arquitectura |
| **Proyecto** | CIG ONE — CABALLERO INDUSTRIAL GROUP |
| **Titular** | Emmanuel Caballero de la Rosa |
| **Dependencias** | Ninguna (tarea raíz) |
| **Bloquea a** | TASK-002 y todas las posteriores |
| **Prioridad** | CRÍTICA — fundacional |
| **Documentos rectores** | `01-VISION.md`, `02-MISION.md`, `03-INFORMACION-GENERAL.md`, `COPYRIGHT.md`, `DEVELOPER.md`, ADR-001, ADR-002 |

## 2. Contexto

CIG ONE es un ecosistema empresarial industrial construido como **monolito modular con preparación para extracción gradual** (ADR-001). El proyecto anterior (CIG-MANUFACTURING) demostró dos lecciones que esta tarea debe convertir en imposibilidades técnicas, no en buenas intenciones:

1. **Los límites entre módulos que solo existen en documentación se erosionan.** Un `import` cruzado basta para romper la extraibilidad. Por eso los límites se validarán en CI y **el build fallará** si se violan.
2. **La integridad numérica delegada al ORM se pierde silenciosamente.** Con SQLite, `Decimal` persistía como `REAL`. Con PostgreSQL `NUMERIC` se resuelve, pero debe **probarse empíricamente** en esta tarea, no asumirse.

Esta tarea no construye funcionalidad de negocio. Construye **el suelo sobre el que se apoyará todo lo demás** y las barreras que impedirán que se degrade.

## 3. Visión

Que ningún desarrollador —humano o agente— pueda introducir en CIG ONE una violación de arquitectura, una dependencia no auditada, un secreto expuesto o un dato numérico corrupto **sin que el sistema lo rechace automáticamente antes del merge**.

## 4. Meta

Un repositorio que, clonado en una máquina Linux limpia **sin privilegios de administrador**, se levanta con un solo comando, queda verificado con un solo comando, y **rechaza** con un solo comando cualquier violación de los ADR.

## 5. Objetivo

Entregar el monorepo CIG ONE inicializado, con entorno PostgreSQL portable reproducible, cadena de herramientas determinista, guardrails de arquitectura ejecutables y evidencia verificable de que todo lo anterior funciona.

## 6. Rol

**Ingeniero de Plataforma y DevSecOps Sénior**, con especialidad en monorepos TypeScript, Cadena de Suministro (NIST SP 800-161) y PostgreSQL en espacio de usuario.

## 7. Misión

Levantar la fundación técnica de CIG ONE de forma **determinista, idempotente, auditable y sin privilegios**, demostrando con evidencia ejecutable —no con afirmaciones— que cada control impuesto funciona.

## 8. Entorno de ejecución

| Recurso | Valor |
|---|---|
| SO | Linux |
| RAM | 4 GB (límite duro — configurar en consecuencia) |
| Almacenamiento | SSD NVMe, capacidad no garantizada: **asumir escasez** |
| Privilegios | **Sin `sudo`** |
| Red | Acceso a Internet y a búsqueda web |
| Herramientas disponibles | `curl`, `wget`, `tar`, `unzip`, `node`, `python3`, `git`, y otras |
| Permitido | Instalar dependencias en espacio de usuario, binarios portables, procesos propios, puertos ≥1024 |

**Presupuesto de recursos obligatorio (4 GB):**
- PostgreSQL: `shared_buffers=64MB`, `work_mem=4MB`, `maintenance_work_mem=32MB`, `max_connections=20`, `listen_addresses='127.0.0.1'`.
- Turborepo: `--concurrency=2`.
- Vitest: `maxWorkers=2`.
- Builds Node: `NODE_OPTIONS=--max-old-space-size=1536`.
- Nada de contenedores Docker anidados ni servicios residentes innecesarios.

**Puertos (configurables por `.env`, con estos valores por omisión):** API `3100`, Web `3000`, PostgreSQL `5433` (se evita 5432 para no colisionar con instalaciones preexistentes).

## 9. Archivos involucrados (estructura exacta a generar)

```text
cig-one/
├── .github/workflows/ci.yml
├── .husky/pre-commit
├── .husky/commit-msg
├── docs/
│   ├── adr/
│   │   ├── 00-INDICE.md
│   │   ├── ADR-001-monolito-modular-extraccion.md      # texto aprobado, NO inventar
│   │   └── ADR-002-stack-tecnologico.md                # texto aprobado, NO inventar
│   ├── 00-FUNDACION.md                                # cómo se levanta y verifica el repo
│   └── EVIDENCIA-TASK-001.md                          # salidas reales de comandos
├── tools/
│   ├── bootstrap.sh            # orquesta: toolchain → postgres → deps → migrate → verify
│   ├── lib/comun.sh            # set -Eeuo pipefail, trap, logging, helpers idempotentes
│   ├── toolchain.sh            # Node LTS + pnpm pinned, con verificación SHA-256
│   ├── postgres-install.sh     # descarga/verifica binarios portables
│   ├── postgres-up.sh
│   ├── postgres-down.sh
│   ├── postgres-status.sh
│   ├── verify-boundaries.sh    # prueba negativa de límites entre módulos
│   ├── verify-decimal.sh       # prueba de ida y vuelta NUMERIC exacto
│   └── MANIFIESTO-BINARIOS.json # url, versión, sha256, fecha, tamaño de cada binario
├── apps/
│   ├── api/                    # NestJS — solo /health, sin negocio
│   └── web/                    # Next.js App Router — solo página de estado
├── packages/
│   ├── core/                   # esqueleto VACÍO de CIG CORE (sin lógica de negocio)
│   ├── contracts/              # esquemas Zod + tipos compartidos (esqueleto)
│   ├── database/               # Prisma: schema, migraciones, cliente
│   └── config/                 # presets compartidos: tsconfig, eslint, vitest
├── .env.example
├── .npmrc
├── .nvmrc
├── .gitignore
├── .gitattributes
├── .editorconfig
├── .dependency-cruiser.cjs
├── eslint.config.mjs
├── commitlint.config.cjs
├── package.json
├── pnpm-workspace.yaml
├── turbo.json
├── tsconfig.base.json
├── COPYRIGHT.md                # provisto por el titular
├── DEVELOPER.md                # provisto por el titular
└── README.md
```

**Prohibido crear en esta tarea:** modelos de negocio, entidades de dominio, autenticación, bus de eventos, módulos CIG-*, objetos de valor numéricos. Van en tareas posteriores.

## 10. Estándares aplicables

| Marco | Aplicación concreta en esta tarea |
|---|---|
| **ISO/IEC 27001:2022 — A.8.25, A.8.28, A.8.31** | Ciclo de desarrollo seguro, codificación segura, separación de entornos dev/prod |
| **ISO/IEC 27001:2022 — A.8.9, A.8.15** | Configuración endurecida por omisión; registro de evidencia auditable |
| **NIST SP 800-53 — CM-2, CM-6, SI-7** | Línea base de configuración, ajustes de seguridad, verificación de integridad (SHA-256) |
| **NIST SP 800-161** | Dependencias pinadas, lockfile congelado, SBOM, auditoría de paquetes |
| **OWASP ASVS v4 — V1, V14** | Arquitectura documentada, configuración de build y dependencias seguras |
| **OWASP Top 10 — A06, A08** | Componentes vulnerables/desactualizados, fallos de integridad de software y datos |
| **12-Factor App** | Configuración por entorno, paridad dev/prod, procesos desechables |
| **ADR-001 / ADR-002** | Límites de módulo ejecutables; stack aprobado sin desviaciones |

## 11. Prohibiciones (violación = tarea rechazada)

**Entorno**
1. 🚫 `sudo`, `apt`, `yum`, `dnf`, `apk`, o cualquier gestor de paquetes del sistema.
2. 🚫 Escritura en `/etc`, `/usr`, `/var`, `/opt`, `/srv`. Todo vive bajo el workspace o `$HOME`.
3. 🚫 Servicios systemd globales. Solo procesos en espacio de usuario gestionados por los scripts.
4. 🚫 Ejecutar `curl … | bash` sin verificación previa de checksum.
5. 🚫 PostgreSQL escuchando en `0.0.0.0` o con autenticación `trust`. Debe ser `127.0.0.1` + `scram-sha-256`.

**Cadena de suministro**
6. 🚫 `npm` o `yarn`. Solo `pnpm`, con versión exacta declarada en `packageManager`.
7. 🚫 Rangos `^` o `~` en dependencias. **Versiones exactas.** `.npmrc` con `save-exact=true`.
8. 🚫 `pnpm install` sin `--frozen-lockfile` en CI.
9. 🚫 Dependencias no usadas, abandonadas o con avisos de seguridad sin documentar.
10. 🚫 `postinstall` que descargue binarios no verificados. Los builds nativos permitidos se declaran explícitamente en la allowlist de pnpm (`onlyBuiltDependencies`).

**Arquitectura**
11. 🚫 `import` de `apps/web` hacia `apps/api` o viceversa.
12. 🚫 `import` entre módulos de negocio, o hacia rutas internas (`*/internal/*`, `*/src/*` de otro paquete). Solo API pública vía `exports` del paquete.
13. 🚫 Lógica de negocio en `packages/core` (ADR-001, Regla 4).
14. 🚫 Acceso a datos fuera de `packages/database`.
15. 🚫 `any`, `@ts-ignore`, `@ts-expect-error` sin comentario justificativo referenciado a una tarea. `strict: true` sin excepciones.

**Datos y secretos**
16. 🚫 `Float` / `Real` / `double precision` en columnas de cantidades, costos o medidas. Solo `NUMERIC(15,6)` / `NUMERIC(15,4)`.
17. 🚫 `parseFloat`, `Number()`, `+valor` o aritmética nativa sobre valores decimales de dominio.
18. 🚫 `.env` con valores reales versionado. Solo `.env.example` con marcadores.
19. 🚫 Secretos, contraseñas o tokens en logs, consola, argumentos de proceso (`ps aux`) o en el ZIP.
20. 🚫 `console.log` en código de servidor; usar el logger estructurado con redacción de campos sensibles.

**Proceso**
21. 🚫 Inventar URLs, versiones, rutas o comportamientos. **Verificar y citar evidencia.**
22. 🚫 Marcar como "hecho" algo no ejecutado. La evidencia son salidas reales de comandos.
23. 🚫 Redactar texto legal. `LICENSE` lo provee el titular.
24. 🚫 Ampliar el alcance. Si algo falta, se reporta; no se añade por iniciativa propia.

## 12. Alcance

**Dentro:** monorepo, toolchain pinado, PostgreSQL portable, Prisma baseline técnico, esqueletos de apps y paquetes, guardrails (ESLint + dependency-cruiser + hooks + CI), documentación operativa y evidencia.

**Fuera:** cualquier funcionalidad de negocio, autenticación, auditoría, bus de eventos, objetos de valor, despliegue productivo, endurecimiento de SO, configuración de GitHub (branch protection, secrets) por falta de permisos.

## 13. Cómo debe trabajar

### Fase 0 — Reconocimiento y contrato de entorno
1. Inventariar el entorno: distro, `uname -m`, glibc/musl, versiones de `node`, `python3`, `git`, espacio libre, RAM, puertos ocupados.
2. Determinar el **Node.js LTS activo** y la versión de `pnpm` a fijar. Verificar en fuente oficial; **no asumir**. Registrar en `.nvmrc` y `packageManager`.
3. Elegir la fuente de binarios portables de PostgreSQL 16.x compatibles con la libc detectada. **Verificar SHA-256** y registrar `url`, `versión`, `sha256`, `fecha`, `bytes` en `tools/MANIFIESTO-BINARIOS.json`.
4. Si el sandbox corre como `root`: `initdb` se niega a ejecutar como root. Resolver en espacio de usuario y **documentar la solución**; si no es resoluble sin privilegios, **detenerse y reportar bloqueo**.
5. Escribir el inventario en `docs/EVIDENCIA-TASK-001.md` §1.

### Fase 1 — Toolchain y esqueleto del monorepo
6. `tools/lib/comun.sh` con `set -Eeuo pipefail`, `trap` de errores con línea, logging sin secretos y helpers idempotentes. **Todos los scripts deben ser idempotentes**: reejecutarlos no rompe ni duplica nada.
7. `tools/toolchain.sh`: instala/activa Node y pnpm pinados en espacio de usuario, con verificación de integridad.
8. Crear workspaces, `tsconfig.base.json` (`strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, `noFallthroughCasesInSwitch`), `turbo.json`, `.npmrc`, `.editorconfig`, `.gitattributes` (LF forzado).
9. `packages/config` centraliza presets; **ningún paquete duplica configuración**.
10. Estrategia de módulos, obligatoria para evitar fricción Nest/Next: `apps/api` en CommonJS (Nest), `apps/web` en ESM, `packages/*` compilados con `tsup` a **dual ESM+CJS** con `exports` map y tipos. Cada paquete expone **solo** su API pública.

### Fase 2 — PostgreSQL portable
11. `postgres-install.sh`: descarga, verifica checksum, extrae en `tools/postgres/`, `initdb` en `tools/pgdata/` con `--auth-host=scram-sha-256`, locale `C.UTF-8`, encoding `UTF8`, zona horaria `UTC`.
12. Aplicar el presupuesto de recursos de §8. Password generada con `openssl rand -hex 24`, escrita en `.env` con `chmod 600`, **nunca impresa en consola ni pasada por argv**.
13. `postgres-up.sh` / `down.sh` / `status.sh` con `pg_ctl` y espera activa de `pg_isready` con timeout y fallo explícito.
14. Crear `cig_one_dev` y `cig_one_test`.
15. `tools/postgres/`, `tools/pgdata/`, `.env` y `node_modules/` en `.gitignore` y **excluidos del ZIP**.

### Fase 3 — Prisma baseline y prueba de integridad numérica
16. `packages/database/prisma/schema.prisma`: datasource PostgreSQL, generator client. **Sin modelos de negocio.**
17. Un único modelo técnico `core_healthcheck` con `id`, `creadoEn DateTime @default(now()) @db.Timestamptz` y `valorDecimal Decimal @db.Decimal(15,6)`. Su propósito es **probar la frontera numérica**, no representar negocio.
18. Migración `0001_init` generada con `prisma migrate dev` y **versionada**. Prohibido editar migraciones ya generadas.
19. `tools/verify-decimal.sh`: inserta `0.1` y `0.2`, suma en SQL, y afirma que el resultado es exactamente `0.3`; inserta un valor con 7 decimales y **afirma que PostgreSQL lo rechaza o redondea según la precisión declarada** (documentar el comportamiento observado). Debe fallar el script si la aserción no se cumple.

### Fase 4 — Guardrails (el corazón de la tarea)
20. `eslint.config.mjs` (flat config) con: typescript-eslint estricto, `no-restricted-imports` para límites, `eslint-plugin-header` imponiendo **exactamente** el encabezado de `COPYRIGHT.md` en `.ts`/`.tsx`/`.prisma`, prohibición de `console.*`, `no-floating-promises`, `import/no-cycle`.
21. `.dependency-cruiser.cjs` como **autoridad de arquitectura**: reglas `error` para app↔app, módulo↔módulo, acceso a internals, ciclos y huérfanos.
22. `tools/verify-boundaries.sh` — **prueba negativa obligatoria**: crea un archivo temporal que viola cada regla, ejecuta el linter, **exige código de salida distinto de cero**, elimina el archivo y reporta. Si la violación pasa, el script falla. Un guardrail no probado no es un guardrail.
23. Husky + lint-staged (lint + typecheck de lo staged) + commitlint (Conventional Commits).
24. `gitleaks` en pre-commit y en CI, con binario verificado por checksum.
25. `.github/workflows/ci.yml`: `pnpm install --frozen-lockfile` → typecheck → lint → depcruise → test → build → `pnpm audit` (falla en high/critical) → Semgrep → SBOM CycloneDX → gitleaks. Concurrency 2. Caché de pnpm store. **Todo job bloqueante.**

### Fase 5 — Apps mínimas y verificación integral
26. `apps/api`: NestJS con `GET /health` que devuelve estado y versión leída de `package.json` (fuente única). Validación de entorno con Zod y **fail-fast**: si falta una variable requerida, el proceso no arranca.
27. `apps/web`: Next.js App Router con una página que consulta `/health`. Sin lógica de negocio.
28. `packages/core` y `packages/contracts`: esqueletos con su API pública vacía y un test que verifica que el paquete compila y se importa correctamente.
29. Script raíz `pnpm verify` que ejecuta **toda** la cadena de verificación y termina con código ≠ 0 ante cualquier fallo.
30. `tools/bootstrap.sh`: de máquina limpia a entorno verificado en un comando.
31. Ejecutar todo, capturar salidas reales en `docs/EVIDENCIA-TASK-001.md`.

### Fase 6 — Empaquetado
32. Generar `CIG-ONE-TASK-001.zip` excluyendo `node_modules`, `tools/postgres`, `tools/pgdata`, `.env`, `.next`, `dist`, `.turbo`. **Incluir** `pnpm-lock.yaml`, manifiesto de binarios y evidencia.
33. Verificar el ZIP: extraer en directorio limpio, ejecutar `tools/bootstrap.sh` y `pnpm verify`. **Un ZIP que no se reconstruye desde cero no está entregado.**

## 14. Entregables en `.zip`

**Archivo:** `CIG-ONE-TASK-001.zip`

| # | Entregable | Criterio |
|---|---|---|
| 1 | Monorepo completo | Estructura de §9, sin directorios excluidos |
| 2 | Scripts de bootstrap y ciclo de vida PG | Idempotentes, `shellcheck` limpio, sin `sudo` |
| 3 | `MANIFIESTO-BINARIOS.json` | URL + versión + SHA-256 verificado de cada binario |
| 4 | `pnpm-lock.yaml` | Congelado; `--frozen-lockfile` funciona |
| 5 | Migración `0001_init` | Aplicada y verificada contra PG portable |
| 6 | Guardrails | ESLint + dependency-cruiser + hooks + CI |
| 7 | `docs/EVIDENCIA-TASK-001.md` | Salidas **reales** de cada comando de verificación |
| 8 | `docs/adr/ADR-001` y `ADR-002` | Texto aprobado transcrito, sin reinterpretación |
| 9 | `docs/00-FUNDACION.md` | Guía de arranque y verificación desde cero |
| 10 | `README.md` | Inicio rápido, comandos, mapa del repo |
| 11 | `INFORME-FINAL.md` | Qué se hizo, qué no, desviaciones, bloqueos, riesgos |
| 12 | Encabezados de copyright | En el 100% de los archivos fuente, verificado por lint |

## 15. Criterios de aceptación (Definition of Done)

Cada punto se demuestra con salida de comando en `EVIDENCIA-TASK-001.md`. **Sin evidencia, no está hecho.**

- [ ] `tools/bootstrap.sh` funciona en máquina limpia sin `sudo` y es reejecutable sin error.
- [ ] `grep -rn "sudo" tools/ .github/` no devuelve coincidencias funcionales.
- [ ] PostgreSQL 16 portable responde en `127.0.0.1:5433` con `scram-sha-256`; `pg_isready` OK.
- [ ] `listen_addresses` no es `0.0.0.0`; ningún `trust` en `pg_hba.conf`.
- [ ] `prisma migrate deploy` aplica limpio sobre BD vacía.
- [ ] `tools/verify-decimal.sh` demuestra `0.1 + 0.2 = 0.3` exacto en PostgreSQL.
- [ ] `tools/verify-boundaries.sh` **falla correctamente** ante cada violación inyectada.
- [ ] `pnpm verify` termina en 0; y termina en ≠0 si se rompe algo a propósito.
- [ ] `pnpm install --frozen-lockfile` no modifica el lockfile.
- [ ] No existen `^` ni `~` en ninguna dependencia de ningún `package.json`.
- [ ] `pnpm audit` sin high/critical; excepciones documentadas con justificación y fecha de revisión.
- [ ] `gitleaks` sin hallazgos; `.env` no está en el árbol versionado ni en el ZIP.
- [ ] El ZIP se extrae en directorio limpio y `bootstrap.sh` + `verify` pasan.
- [ ] Consumo de RAM durante `verify` documentado y dentro de 4 GB.
- [ ] `LICENSE` reportado como bloqueo si el titular no lo proveyó. **No redactado por el agente.**

## 16. Qué NO debe hacer (conducta)

- **No improvisar.** Ante ambigüedad o imposibilidad: detenerse, documentar en `INFORME-FINAL.md` con la alternativa más leal al objetivo, y esperar decisión. No elegir en silencio.
- **No simular éxito.** Prohibido reportar "probado" sin ejecución real. Prohibido `|| true`, `--force`, `--no-verify` o desactivar reglas para que el pipeline pase.
- **No relajar un control porque estorba.** El control es el entregable.
- **No ampliar alcance.** Nada de "ya que estaba, agregué…".
- **No ocultar errores.** Un fallo documentado vale más que un éxito falso.
- **No asumir versiones ni URLs.** Verificar en fuente oficial y citar.
- **No dejar procesos huérfanos.** Todo lo que se levanta, se apaga con `postgres-down.sh`.
- **No tocar texto legal.**

## 17. Protocolo de bloqueo

Si algo es inviable en el sandbox:
1. Detener esa fase (no continuar sobre una base rota).
2. Registrar en `INFORME-FINAL.md`: qué se intentó, comando exacto, error literal, causa raíz, impacto, **alternativa propuesta**.
3. Continuar con las fases independientes que no dependan del bloqueo.
4. Marcar la tarea como **PARCIAL — BLOQUEADA**, nunca como completada.

## 18. Trazabilidad

| Requisito | Control que lo garantiza | Evidencia |
|---|---|---|
| ADR-001 R1/R2 — módulos aislados | dependency-cruiser + ESLint | `verify-boundaries.sh` |
| ADR-001 R3 — propiedad de datos | Acceso a BD solo en `packages/database` | depcruise |
| ADR-001 R4 — CORE sin negocio | Regla de lint + revisión | depcruise |
| ADR-010 (lección) — NUMERIC exacto | `@db.Decimal` + prueba SQL | `verify-decimal.sh` |
| NIST SI-7 — integridad | SHA-256 de binarios | `MANIFIESTO-BINARIOS.json` |
| NIST 800-161 — suministro | Versiones exactas + lockfile + audit + SBOM | CI |
| ISO 27001 A.8.15 — evidencia | Registro de verificación | `EVIDENCIA-TASK-001.md` |
| OWASP A05 — configuración | PG loopback + scram + fail-fast env | `postgres-status.sh` |

---

**Fin de TASK-001.**

---

Dos cosas que necesito de ti antes de que sueltes al agente:

1. **`LICENSE`** — es el único bloqueo real. `COPYRIGHT.md` y `DEVELOPER.md` lo referencian y no existe. Sin ese archivo, la protección legal que diseñaste queda incompleta: los avisos afirman términos que no están escritos en ninguna parte. Puedo proponerte una estructura de licencia propietaria, pero **el texto debe validarlo un abogado** y firmarlo tú; no lo voy a redactar como si fuera vinculante.

2. **Confirmación del recorte de alcance** — moví los objetos de valor numéricos a TASK-002 a propósito. TASK-001 son unos 33 pasos verificables; mezclarle dominio habría duplicado la superficie de fallo y diluido la evidencia. Si prefieres incluirlos, lo hago, pero mi recomendación profesional es mantener el corte.

Cuando me digas, preparo **TASK-002: Núcleo de Integridad Numérica** con `decimal.js` real, sin un solo flotante.