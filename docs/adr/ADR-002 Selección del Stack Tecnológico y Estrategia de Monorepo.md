📜 ADR-002: Selección del Stack Tecnológico y Estrategia de Monorepo

Estado: PENDIENTE DE APROBACIÓN

Fecha: 03 de Diciembre de 2026

Proyecto: CIG ONE (CABALLERO INDUSTRIAL GROUP)

1\. Contexto

El ecosistema CIG ONE requiere un stack tecnológico que garantice: tipado estricto de extremo a extremo, capacidad de escalar de un monolito a microservicios sin reescrituras, integridad numérica absoluta (PostgreSQL NUMERIC), y una experiencia de desarrollo que prevenga la degeneración del código (spaghetti).

2\. Decisiones Arquitectónicas

A. Backend: NestJS (✅ APROBADO)

Decisión: Usar NestJS como framework principal del backend.

Justificación: Arquitectura modular nativa, inyección de dependencias, soporte de primera clase para TypeScript y una ruta de migración a microservicios trivial (NestJS Microservices o extracción a app independiente).

B. Frontend: Next.js (App Router) + React 19

Decisión: Usar Next.js en modo App Router para la capa de presentación, alojado como un workspace independiente en el monorepo.

Justificación:

Server Components: Permiten mover la lógica de obtención de datos al servidor, reduciendo el bundle de JavaScript enviado al cliente (crítico para redes industriales con ancho de banda limitado).

Ecosistema: Es el estándar de la industria para React empresarial. Integración nativa con Turborepo.

Desacoplamiento: Al estar en un workspace separado, el frontend solo consume la API de NestJS a través de contratos tipados. Si mañana el frontend se reescribe en Vue o se separa en un repo distinto, el backend no se entera.

Alternativa descartada (Vite + React puro): Aunque es más ligero, obliga a gestionar el enrutamiento, la hidratación y el SEO manualmente, y no aporta beneficios reales de desacoplamiento que Next.js no pueda hacer mejor en un monorepo.

C. Acceso a Datos (ORM): Prisma ORM

Decisión: Usar Prisma ORM sobre PostgreSQL 16+.

Justificación:

Integridad Numérica: En el proyecto anterior, el uso de SQLite causó que los Decimal de Prisma se mapearan a REAL (float), causando errores de precisión. Con PostgreSQL 16+, Prisma mapea Decimal nativamente a NUMERIC, resolviendo la causa raíz del problema anterior y garantizando precisión contable e industrial exacta.

Seguridad de Tipos: Genera tipos de TypeScript estrictos a partir del esquema, previniendo errores de acceso a datos en tiempo de compilación.

Migraciones Auditables: El historial de migraciones de Prisma es lineal, versionado y predecible, esencial para entornos regulados (ISO 9001/27001).

Alternativa descartada (Drizzle ORM): Aunque es más ligero y "SQL-like", su motor de migraciones es menos maduro y requiere más código boilerplate para garantizar la integridad estricta que Prisma ofrece out-of-the-box. En un sistema donde la trazabilidad es "tolerancia nula", la robustez de Prisma supera a la ligereza de Drizzle.

D. Estrategia de Monorepo: Turborepo + pnpm

Decisión: Usar pnpm como gestor de paquetes y Turborepo como orquestador de tareas.

Justificación:

Aislamiento de Dependencias: pnpm usa un almacén global y enlaces simbólicos, evitando el "phantom dependencies" (importar paquetes que no están en tu package.json), un anti-patrón de seguridad común en npm/yarn.

Caché Inteligente: Turborepo cachea las tareas de build, lint y test. Si no cambió el código de @cig/core, no lo recompila, ahorrando minutos valiosos en CI/CD.

Estructura Clara: Permite definir workspaces como apps/web (Next.js), apps/api (NestJS), y packages/core (Contratos, utilidades, tipos).

3\. Estructura Propuesta del Monorepo

cig-one/
├── .github/                 # Pipelines de CI/CD (Semgrep, Tests, Build)
├── apps/
│   ├── api/                 # NestJS (Backend principal)
│   └── web/                 # Next.js (Frontend principal)
├── packages/
│   ├── core/                # CIG CORE: Utilidades, integridad numérica, eventos
│   ├── contracts/           # Contratos compartidos (Tipos, Esquemas Zod, DTOs)
│   ├── database/            # Esquema Prisma y cliente generado (compartido)
│   └── ui/                  # (Opcional) Librería de componentes shadcn/ui compartida
├── package.json             # Raíz del monorepo (pnpm workspaces)
├── pnpm-workspace.yaml      # Definición de workspaces
├── turbo.json               # Configuración de caché y pipelines de Turborepo
└── .eslintrc.js             # Reglas estrictas (ej: prohibir imports cruzados entre apps)

### 4\. Consecuencias y Mandatos

-   **Mandato 1:** El frontend (`apps/web`) **NUNCA** importará directamente del backend (`apps/api`). Toda comunicación se dará a través de los tipos definidos en `packages/contracts` y llamadas HTTP/gRPC a la API.
-   **Mandato 2:** El esquema de Prisma (`packages/database`) es la **única fuente de verdad** para la estructura de datos. No se permiten consultas SQL crudas sin una justificación arquitectónica documentada.
-   **Mandato 3:** `pnpm` es el único gestor de paquetes permitido. Se rechazará cualquier PR que incluya un `package-lock.json` o `yarn.lock`.
