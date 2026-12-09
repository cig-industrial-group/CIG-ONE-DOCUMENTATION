# TASK-001: Inicialización del Repositorio y Configuración Base

**Proyecto:** CIG ONE · **Fase 1:** Fundación del Core

---

## 1. Contexto del Proyecto

- **Nombre:** CIG ONE
- **Visión:** Ecosistema empresarial modular para manufactura industrial con arquitectura Core + Módulos Descargables
- **Modelo:** Licenciamiento por módulos (perpetuo/suscripción) con validación online + grace period de 72 h
- **Arquitectura:** Core (cascarón base) + módulos independientes descargables desde GitHub Releases

**Stack tecnológico**

| Capa | Tecnología |
|---|---|
| Framework | Next.js 16 (App Router) |
| UI | React 19 |
| Lenguaje | TypeScript (modo estricto) |
| ORM | Prisma (latest) |
| Base de datos | PostgreSQL 16+ |
| CSS | Tailwind CSS 4 |
| Componentes UI | shadcn/ui (latest) |
| Hash de contraseñas | @node-rs/argon2 (latest) |
| JWT | jose (latest) |
| Estado | React Query (latest) |
| Runtime | Bun (latest) |

## 2. Principios Fundamentales

1. **Fail-Fast:** si una validación crítica falla, el sistema se niega a operar.
2. **Defensa en profundidad:** validación criptográfica en cada capa.
3. **SOLID:** SRP, OCP, LSP, ISP y DIP aplicados rigurosamente.
4. **Trazabilidad absoluta:** registros inmutables y auditoría completa.
5. **Integridad numérica:** `NUMERIC` nativo de PostgreSQL (`Decimal` en Prisma); prohibido Float/Double.

## 3. Prohibiciones Absolutas

- Usar Float/Double para cantidades (solo Decimal/NUMERIC).
- Lógica de negocio en rutas API (solo validación + delegación).
- Foreign Keys hacia entidades de negocio (usar referencias suaves).
- Hardcodear URLs de configuración (usar bootstrap remoto).
- Usar bcrypt (usar Argon2id).
- Texto hardcodeado en UI (todo vía i18n).

## 4. Misión

Establecer la base del repositorio con herramientas de calidad, formateo, seguridad y control de versiones desde el día cero. Garantizar que cada commit sea verificable, formateado consistentemente y cumpla con los estándares de código.

## 5. Archivos Esperados

```
/
├── package.json
├── bun.lockb
├── tsconfig.json
├── next.config.ts
├── .env.example
├── .eslintrc.json
├── .prettierrc
├── .husky/
│   ├── pre-commit
│   └── commit-msg
├── commitlint.config.js
├── lint-staged.config.js
└── README.md
```

## 6. Criterios de Aceptación

1. Proyecto inicializado con `bun init` y Bun como gestor de paquetes.
2. TypeScript con `"strict": true`, `"noImplicitAny": true`, `"strictNullChecks": true`.
3. ESLint con reglas de Next.js, React, TypeScript y seguridad (`eslint-plugin-security`).
4. Prettier con reglas consistentes (`semi`, `singleQuote`, `trailingComma`).
5. Husky con hooks:
   - `pre-commit`: ejecuta `lint-staged` (ESLint + Prettier en archivos modificados).
   - `commit-msg`: valida el formato con commitlint (Conventional Commits).
6. `.env.example` documenta **todas** las variables de entorno necesarias:
   ```
   DATABASE_URL=postgresql://user:password@localhost:5432/cig_one
   JWT_SECRET=
   ARGON2_TIME_COST=3
   ARGON2_MEMORY_COST=65536
   ARGON2_PARALLELISM=4
   BOOTSTRAP_REMOTE_URL=
   LICENSE_VALIDATION_URL=
   GITHUB_RELEASES_URL=
   ```
7. `README.md` incluye instrucciones de instalación, configuración y primeros pasos.
8. Los scripts `bun run lint` y `bun run format` funcionan correctamente.
9. Un commit de prueba pasa todos los hooks sin errores.

## 7. Referencias Normativas

- **NIST SP 800-53 CM-2:** Control de configuración de línea base.
- **ISO/IEC 27001:2022 A.8.25:** Desarrollo seguro.
- **OWASP ASVS 1.14:** Configuración de seguridad.

## 8. Dependencias Técnicas

```json
{
  "devDependencies": {
    "typescript": "^5.3.0",
    "eslint": "^8.56.0",
    "prettier": "^3.2.0",
    "husky": "^9.0.0",
    "lint-staged": "^15.2.0",
    "@commitlint/cli": "^18.4.0",
    "@commitlint/config-conventional": "^18.4.0",
    "eslint-plugin-security": "^2.1.0"
  }
}
```

---

## 9. Resultado de Auditoría (rama `feat/tarea-003-autenticacion-criptografica`, 2026-12-08)

> Revisión estática del código; no se ejecutaron instalación, lint, typecheck ni hooks.

**Veredicto: cumple en lo esencial, con 3 brechas.**

| # | Criterio | Estado | Observación |
|---|---|---|---|
| 1 | Bun como gestor | Parcial | `packageManager: bun@1.4.5`, pero **no hay `bun.lock`** en la raíz |
| 2 | TypeScript estricto | Cumple | `strict`, `noImplicitAny`, `strictNullChecks` y más opciones activas |
| 3 | ESLint + seguridad | Cumple | ESLint 9 (flat config) con Next y `eslint-plugin-security`; difiere del `.eslintrc.json` del spec |
| 4 | Prettier | Cumple | `semi: true`, `trailingComma: all`; usa comillas dobles |
| 5 | Husky | Cumple | `pre-commit` con `lint-staged`, `commit-msg` con `commitlint` (+ tipo `security`); la config de lint-staged vive en `package.json` |
| 6 | `.env.example` | Parcial | Usa `AUTH_SECRET`, `BOOTSTRAP_URL`, `DATA_DIR`; faltan `ARGON2_*`, `LICENSE_VALIDATION_URL`, `GITHUB_RELEASES_URL` |
| 7 | README | Cumple | Incluye instalación, configuración, scripts y hooks |
| 8 | Scripts `lint` y `format` | No verificado | Definidos en `package.json`; no se ejecutaron |
| 9 | Commit de prueba | No verificado | No se ejecutó |

**Brechas a corregir**

1. Generar y versionar `bun.lock`.
2. `.env.example` indica que `src/instrumentation.ts` aborta el arranque sin `AUTH_SECRET`, pero ese archivo no existe (el Fail-Fast ocurre de forma tardía, en el primer login).
3. Confirmar si las variables distintas a las del spec son intencionales (bootstrap remoto).
