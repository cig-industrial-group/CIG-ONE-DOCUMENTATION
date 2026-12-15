# ADR-018: Correcciones Técnicas sobre los Samples de Implementación de TAREAs 001–017

## Estado

**✅ Aceptado (2026-12-12)**

## Contexto

Durante la implementación del Core de CIG ONE (TAREAs 001–017) se ejecutó la verificación completa del sistema en un entorno real (PostgreSQL 16.2, Redis 8, Bun 1.3.14, Chromium/Playwright): `bun install` sin warnings de peers, `tsc --noEmit` sin errores, `eslint` sin errores, 84 pruebas Vitest unitarias/de integración con cobertura >80% en los núcleos críticos, build de producción exitoso y 6 pruebas E2E pasando.

Esa verificación evidenció que varios **samples de código de las tareas contienen defectos o inconsistencias** (entre tareas, con las ESPECs o con la plataforma) que, de copiarse literalmente, romperían la compilación, las pruebas de aceptación de las propias tareas o la operación del sistema. Este ADR documenta cada corrección aplicada, su justificación y su alternativa descartada, para revisión y aprobación del titular. Ninguna corrección modifica contratos de negocio; todas preservan la intención normativa de la fuente (tareas + ESPECs + ADRs).

## Decisión

Aplicar las correcciones siguientes, cada una con la fuente normativa prevalente:

### 1. Contratos y samples corregidos

| #   | Sample original                                                                                      | Corrección aplicada                                                                                                                                                                                                                                                                     | Fuente que prevalece                                                        |
| --- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| 1   | Cookie `session_token` (TAREA-003)                                                                   | Cookie `session`                                                                                                                                                                                                                                                                        | ESPEC-002 (contrato de APIs: "cookie `session`")                            |
| 2   | Error de login `{ "error": "Credenciales inválidas" }` (TAREA-003)                                   | `{ "error": "CREDENCIALES_INVALIDAS" }`                                                                                                                                                                                                                                                 | ESPEC-002 (códigos de error estables)                                       |
| 3   | Política de contraseña: ESPEC-002/004 exigen composición (mayúsculas/símbolos); TAREA-009 la prohíbe | Política unificada: longitud 12–64, sin espacios al inicio/final, sin secretos comprometidos y **sin reglas de composición** (piso de 12 satisface a ESPEC-002/004; NIST permite mínimos más estrictos que 8)                                                                           | TAREA-009 + NIST SP 800-63B §5.1.1.2 (prohibición explícita de composición) |
| 4   | "Total: 19 permisos" (texto de ESPEC-003)                                                            | Catálogo ENUMERADO de **20** permisos (el listado y la matriz de ESPEC-003, idénticos al sample de TAREA-004, contienen 20)                                                                                                                                                             | ESPEC-003 §Catálogo (enumeración) + TAREA-004                               |
| 5   | Reintentos solo ante `error.code === '40001'/'40P01'` (TAREA-011)                                    | Se reintenta además ante `P2034` y `P2010` con `meta.code=40001/40P01` (forma real en que Prisma reporta conflictos en queries crudas y commits). **Sin esta corrección el criterio 3 de la propia TAREA-011 (concurrencia sin duplicar folios) falla**                                 | Verificación empírica (prueba de concurrencia)                              |
| 6   | SQL crudo con `actualizadoEn` sin comillas (TAREA-011)                                               | Identificadores mixed-case entre comillas dobles (`"actualizadoEn"`): PostgreSQL los pliega a minúsculas si no se citan y la columna no existe                                                                                                                                          | Comportamiento documentado de PostgreSQL                                    |
| 7   | Seed con contraseña de 16 bytes (TAREA-002)                                                          | 18 bytes = 144 bits (ESPEC-004/ADR-011) + 4 roles de sistema (ESPEC-003) + salvaguarda anti-producción                                                                                                                                                                                  | ESPEC-004 Flujo 1 + ESPEC-003 + prohibición de TAREA-002                    |
| 8   | SDK con `import('@/core/...')` desde el paquete (TAREA-013)                                          | Puente `CoreBridge` con `registerCoreBridge()` (DIP): el paquete compila standalone y el Core registra sus servicios al arrancar                                                                                                                                                        | TAREA-013 §Principios (DIP/OCP) + criterio 1 ("se compila sin errores")     |
| 9   | Servicios de API en `src/core/**/api/route.ts` (TAREA-003..009)                                      | Rutas HTTP en `src/app/api/**` (única ubicación válida en App Router) que SOLO validan y delegan al núcleo en `src/core/**`                                                                                                                                                             | Restricción de plataforma Next.js + ESPEC-008 §5.2                          |
| 10  | `i18n/config.ts` con variable `locale` inexistente (TAREA-016)                                       | API `requestLocale` de next-intl v4                                                                                                                                                                                                                                                     | Compilación (la muestra referencia una variable no declarada)               |
| 11  | `registrarFallo` de bootstrap con tipo fijo `BOOTSTRAP_FETCH_FALLIDO` (TAREA-005)                    | Tipo específico por fallo (`BOOTSTRAP_FIRMA_INVALIDA`, `BOOTSTRAP_CONFIG_EXPIRADA`, etc.)                                                                                                                                                                                               | Criterios de aceptación 2 y 3 de la propia TAREA-005                        |
| 12  | Extracción del tarball en `tempDir` y luego `cp(tempDir → rutaFinal)` (TAREA-007)                    | Extracción en `tempDir/extraido` (el sample copiaba también el `.tar.gz` al directorio del módulo) + comparación de rutas con separador para evitar colisiones de prefijo                                                                                                               | ESPEC-007 §Estructura + protección Zip-Slip                                 |
| 13  | `PATCH /api/configuracion/bootstrap` modifica la config firmada (ESPEC-002)                          | Se almacena como `BOOTSTRAP_OVERRIDE` local (air-gapped), sin alterar el payload firmado; la firma sigue siendo la raíz de confianza                                                                                                                                                    | ADR-003 (las URLs provienen del bootstrap firmado)                          |
| 14  | Umbrales de cobertura como números y globs `src/core/auth/**` (TAREA-012)                            | Umbrales como objeto (statements/functions/branches/lines) y globs `**/auth/**` (forma que vitest 1.2.0 efectivamente aplica); se excluyen `**/types/**` (sin lógica ejecutable)                                                                                                        | Verificación empírica con vitest 1.2.0 (pinnado por la tarea)               |
| 15  | TAREA-017 pide crear `ADR-019` multi-empresa con recomendación instancia-por-empresa                 | **No se crea un ADR contradictorio**: ya existe el ADR-017 (Multi-Empresa, ACEPTADO 2026-12-10, modelo híbrido RLS + instancia-por-empresa opcional, que rechaza explícitamente instancia-por-empresa como default). Se implementa `EmpresaContextService` compatible con ambos niveles | ADR-017 aceptado (decisión vigente; evitar dos ADRs mutuamente excluyentes) |

### 2. Compatibilidad de versiones (pines fijados por las tareas)

| Dependencia                            | Pin de la tarea                               | Versión instalada | Razón                                                                                                                                                                                     |
| -------------------------------------- | --------------------------------------------- | ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `next-intl`                            | 3.5.0 (TAREA-016)                             | **4.17.2**        | 3.5.0 declara peers `next ^10–^14`/`react ^16–^18`: con Next 16 + React 19 genera warnings de peers (viola el criterio 1 de TAREA-001). 4.x soporta `next ^16` + `react ^19`              |
| `tailwindcss` / `@tailwindcss/postcss` | 4.0.0 (derivado de "Tailwind CSS 4", ADR-013) | **4.3.5**         | `@tailwindcss/postcss` 4.0.0 tiene un bug confirmado con Turbopack (`Missing field negated on ScannerOptions.sources`) que rompe el build; ADR-013 solo fija "Tailwind CSS 4"             |
| `eslint-config-next`                   | (no fijado)                                   | No usado          | Requiere ESLint ≥9; TAREA-001 fija ESLint 8.56.0. Se configura `@typescript-eslint` 6.21.0 con las reglas exigidas (no-`any`, no non-null assertion, no imports de módulos desde el Core) |

### 3. Ajustes de plataforma Next.js 16 / Turbopack

1. **Instrumentación** (ESPEC-005): `process.exit` no puede aparecer (ni siquiera en rama muerta) en el bundle edge; se adopta el patrón oficial de rama por `NEXT_RUNTIME` con import dinámico del módulo Node (`src/lib/arranque.ts`). El Fail-Fast de producción se conserva.
2. **Estructura i18n**: páginas bajo `app/[locale]/` con `localePrefix: 'as-needed'`; el middleware excluye `/api` (las APIs nunca se redirigen por locale) y la navegación de cliente usa `createNavigation` de next-intl (un push sin prefijo aborta silenciosamente).
3. **Exenciones del guardia de licencia** (TAREA-006): además de `/api/auditoria` y `/api/configuracion`, se eximen `/api/auth/*`, `/api/licencias/*` y `/api/setup/*`. Sin esto, un 402 en el login impediría activar la licencia (interbloqueo del flujo de recuperación, ESPEC-004 Flujos 2–3). Las rutas de negocio quedan bloqueadas con 402 exactamente como exige la tarea.

### 4. Extensiones del modelo de datos

La tabla `Restablecimiento` (requerida por `POST /api/auth/recuperar-password/*` de ESPEC-002, ausente de ESPEC-001) se agrega en la migración **0002_restablecimiento**, sin tocar la `0001_init` (regla de ESPEC-001: "Nunca modificar una migración aplicada").

## Consecuencias

### Positivas

- El sistema verifica TODO el pipeline de aceptación: build, typecheck, lint, 84 pruebas unitarias/integración (>80% en auth/licensing/database/audit) y 6 E2E.
- Cada corrección está anclada a la fuente normativa que prevalece, minimizando el riesgo de desviación de los contratos.
- Los defectos latentes de los samples (concurrencia de folios, cookie de sesión, rutas de módulos) quedan cubiertos por pruebas que fallarían si se reintrodujeran.

### Negativas

- Divergencia documental respecto de los samples: este ADR y el informe final son la trazabilidad obligatoria.
- Mantenimiento de claves de prueba ECDSA P-256 en fixtures (solo entornos de prueba).

### Riesgos

- Que una futura actualización de ESPEC/ADR reintroduzca valores contradictorios.
  - **Mitigación**: las pruebas de aceptación cubren cada corrección (ej. concurrencia de folios, cookie `session`, catálogo de 20 permisos).
- Que se apruebe reversión de algún punto (p. ej. volver al pin `next-intl` 3.5.0).
  - **Mitigación**: requiere bajar también Next a ≤14, con impacto en ADR-013.

## Cumplimiento Normativo

- **NIST SP 800-63B §5.1.1.2**: política de contraseñas sin composición arbitraria (corrección 3).
- **NIST SP 800-53 AU-2 / AU-9**: auditoría con tipos de evento específicos y no bloqueante (correcciones 11 y 5).
- **ISO/IEC 27001 A.8.15 / A.8.25**: integridad de configuración firmada y desarrollo seguro (correcciones 13 y 8).
- **OWASP ASVS 5.3**: cadena de suministro validada con hash y firma (corrección 12).
- **ISO 9001:2015 §7.5**: folios monotónicos verificables en concurrencia (corrección 5).

## Alternativas Consideradas y Rechazadas

1. **Copiar los samples literalmente**: rechazado porque 5 de ellos no compilan o fallan sus propios criterios de aceptación (evidencia en el informe de verificación).
2. **Ajustar las tareas/ESPECs reescribiéndolas en el repositorio**: rechazado por alcance (la documentación normativa es del titular; este ADR registra las desviaciones para aprobación).
3. **Subir/downgrade de Next a versiones que satisfagan los pines exactos**: rechazado porque ADR-013 fija Next.js 16 y React 19 como decisión aprobada.

---

**Pendiente de aprobación por**: Emmanuel Caballero de la Rosa (titular).
