# CIG ONE - Índice de Decisiones Arquitectónicas (ADR)

Este documento lista todas las decisiones arquitectónicas fundamentales del sistema CIG ONE.
Cada ADR sigue el formato estándar de Michael Nygard y está alineado con ISO 27001, NIST SP 800-53 y OWASP ASVS.

## ADRs Fundacionales

| ID | Título | Estado | Fecha |
|---|---|---|---|
| [ADR-001](001-arquitectura-core-modulos.md) | Arquitectura Core + Módulos Descargables | ✅ Aceptado | 2026-12-04 |
| [ADR-002](002-sistema-licencias-grace-period.md) | Sistema de Licencias con Validación Online y Grace Period | ✅ Aceptado | 2026-12-04 |
| [ADR-003](003-bootstrap-remoto-firmado.md) | Configuración de Canales mediante Bootstrap Remoto Firmado | ✅ Aceptado | 2026-12-04 |
| [ADR-004](004-folios-monotonicos.md) | Folios Monotónicos (Series No Reutilizables) | ✅ Aceptado | 2026-12-04 |
| [ADR-005](005-control-acceso-permisos.md) | Control de Acceso por Permisos Granulares | ✅ Aceptado | 2026-12-04 |
| [ADR-006](006-integridad-numerica-numeric.md) | Integridad Numérica Exacta (NUMERIC nativo) | ✅ Aceptado | 2026-12-04 |
| [ADR-007](007-sesiones-jwt-cookies.md) | Sesiones JWT en Cookies httpOnly | ✅ Aceptado | 2026-12-04 |
| [ADR-008](008-referencias-suaves-snapshots.md) | Referencias Suaves + Snapshots para Ledger Inmutable | ✅ Aceptado | 2026-12-04 |
| [ADR-009](009-postgresql-16-obligatorio.md) | PostgreSQL 16+ Obligatorio | ✅ Aceptado | 2026-12-04 |
| [ADR-010](010-papelera-tres-niveles.md) | Papelera de Tres Niveles (Ciclo de Vida de Entidades) | ✅ Aceptado | 2026-12-04 |
| [ADR-011](011-setup-inicial-usuario-default.md) | Setup Inicial con Usuario por Defecto y Cambio Obligatorio | ✅ Aceptado | 2026-12-04 |
| [ADR-012](012-ledger-auditoria-inmutable.md) | Ledger de Auditoría Inmutable (EventoAuditoria) | ✅ Aceptado | 2026-12-04 |
| [ADR-013](013-stack-tecnologico.md) | Stack Tecnológico (Next.js 16, Bun, TypeScript) | ✅ Aceptado | 2026-12-04 |
| [ADR-014](014-internacionalizacion-es-en.md) | Internacionalización Bilingüe (ES/EN) | ✅ Aceptado | 2026-12-04 |
| [ADR-015](015-estrategia-pruebas.md) | Estrategia de Pruebas (Unitarias, E2E, Seguridad) | ✅ Aceptado | 2026-12-04 |

## ADRs de Implementación (Tareas 014-017)

| ID | Título | Estado | Fecha |
|---|---|---|---|
| [ADR-016](016-carga-dinamica-modulos.md) | Estrategia de Carga Dinámica de Módulos | ✅ Aceptado | 2026-12-10 |
| [ADR-017](017-estrategia-multi-empresa.md) | Estrategia Multi-Empresa (Aislamiento de Datos) | ✅ Aceptado | 2026-12-10 |
| [ADR-018](018-hardening-seguridad.md) | Hardening de Seguridad (Headers, Zod, Rate Limiting, PII) | 🔄 Pendiente de Aprobación | 2026-12-12 |

## Convenciones de Estado

- ✅ **Aceptado**: Decisión aprobada y en implementación
- 🔄 **Propuesto**: En revisión, no aprobado aún
- ❌ **Rechazado**: Alternativa considerada pero descartada
- 📝 **Obsoleto**: Reemplazado por otro ADR