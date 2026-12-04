# CIG ONE — Información General del Proyecto

## Resumen Ejecutivo

**CIG ONE** es el ecosistema empresarial integral de **CABALLERO INDUSTRIAL GROUP**, diseñado por **EMMANUEL CABALLERO DE LA ROSA**  para unificar, gobernar y optimizar los procesos de manufactura industrial. El sistema se construye sobre una arquitectura de **Monolito Modular con Preparación para Extracción**, utilizando tecnologías empresariales estándar (NestJS, Next.js, PostgreSQL, Prisma) y siguiendo principios de seguridad Zero-Trust, integridad absoluta y cumplimiento normativo (ISO 9001, ISO 27001, ISO 19011).

---

## Arquitectura Aprobada

### ADR-001: Monolito Modular con Preparación para Extracción Gradual

**Decisión:** adoptar el patrón *Modular Monolith with Extraction Readiness*, regido por cinco reglas inquebrantables:

1. **Módulos Autocontenidos:** cada módulo es internamente cohesivo y externamente aislado. Contiene su propia lógica, rutas, componentes, pruebas y contratos.
2. **Comunicación Exclusiva por Eventos:** los módulos nunca se llaman directamente. Toda comunicación se realiza mediante eventos de dominio (asíncronos) o comandos (síncronos validados por CIG CORE).
3. **Base de Datos Compartida con Propiedad Estricta:** una sola base de datos PostgreSQL, pero cada módulo es propietario exclusivo de sus tablas. Un módulo puede leer tablas de otro módulo, pero nunca escribirlas directamente.
4. **CIG CORE como Infraestructura:** CIG CORE no contiene lógica de negocio específica. Su responsabilidad es: autenticación, autorización, auditoría, bus de eventos, gobierno de datos y utilidades transversales.
5. **Preparación para Extracción:** cada módulo está diseñado como si fuera un futuro microservicio, con contratos explícitos, estado propio, configuración aislada y pruebas independientes.

### ADR-002: Stack Tecnológico

| Componente | Tecnología | Justificación |
|---|---|---|
| **Backend** | NestJS | Arquitectura modular nativa, inyección de dependencias, TypeScript de primera clase, preparación para microservicios |
| **Frontend** | Next.js (App Router) + React 19 | Server Components, ecosistema empresarial, desacoplamiento del backend |
| **Base de Datos** | PostgreSQL 16+ | Integridad numérica nativa (`NUMERIC`), robustez, cumplimiento normativo |
| **ORM** | Prisma | Tipado estricto, migraciones auditables, mapeo nativo de `Decimal` a `NUMERIC` |
| **Monorepo** | Turborepo + pnpm | Aislamiento de dependencias, caché inteligente, estructura clara de workspaces |

---

## Estructura del Monorepo

```text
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
└── .eslintrc.js             # Reglas estrictas (prohibir imports cruzados entre apps)
```

---

## Módulos Iniciales

| Módulo | Responsabilidad |
|---|---|
| **CIG-MANUFACTURING** | Gestión de manufactura y operaciones productivas |
| **CIG-IQC** | Inspección y control de calidad de entrada |
| **CIG-SUPPLY** | Gestión de abastecimiento y proveedores |
| **CIG-INVENTORY** | Gestión y control de inventarios |
| **CIG-ENGINEERING** | Gestión de ingeniería y procesos técnicos |
| **CIG-MAINTENANCE** | Gestión de mantenimiento industrial |

---

## Principios de Diseño Obligatorios

1. **Identidad Centralizada:** todas las soluciones pertenecen a CIG y se ejecutan dentro de CIG ONE.
2. **CORE Permanente:** CIG CORE no se instala ni desinstala como un módulo funcional. Es la infraestructura lógica compartida.
3. **Modularidad Real:** cada módulo tiene responsabilidades y límites propios. Ningún módulo puede acceder a los internals de otro.
4. **Desacoplamiento:** la comunicación entre módulos se realiza exclusivamente mediante contratos versionados y eventos de dominio.
5. **Integridad:** las operaciones sobre un módulo no deben comprometer los demás.
6. **Trazabilidad:** todas las operaciones administrativas y funcionales relevantes quedan auditadas de manera inmutable.
7. **Seguridad Zero-Trust:** autorización central, mínimo privilegio, validación de cada solicitud, protección de credenciales y secretos.
8. **Protección de Datos:** retirar un módulo no significa eliminar automáticamente sus registros históricos.
9. **Compatibilidad:** actualizaciones y sustituciones deben validar contratos, dependencias y migraciones.
10. **Cumplimiento por Diseño:** las normativas ISO son intrínsecas al diseño del sistema, no una capa adicional.

---

## Roadmap de Alto Nivel

### Fase 1: Fundación (Meses 1-3)

- Inicialización del monorepo con Turborepo + pnpm.
- Implementación de CIG CORE: autenticación, autorización, auditoría, bus de eventos.
- Desarrollo del primer módulo: **CIG-MANUFACTURING** (MVP).
- Configuración de CI/CD con Semgrep, pruebas automatizadas y validación de contratos.

### Fase 2: Expansión (Meses 4-6)

- Desarrollo de **CIG-IQC** y **CIG-INVENTORY**.
- Integración entre módulos mediante eventos de dominio.
- Implementación de trazabilidad completa (snapshots JSONB, ledger inmutable).
- Pruebas de integración y auditoría de cumplimiento ISO.

### Fase 3: Consolidación (Meses 7-9)

- Desarrollo de **CIG-SUPPLY**, **CIG-ENGINEERING** y **CIG-MAINTENANCE**.
- Optimización de rendimiento y escalabilidad.
- Documentación técnica y capacitación de usuarios.
- Despliegue en producción (On-Premise o híbrido).

### Fase 4: Evolución (Meses 10+)

- Evaluación de extracción de módulos hacia microservicios (si el negocio lo justifica).
- Incorporación de nuevas capacidades (IoT, Edge Computing, Analytics).
- Expansión a múltiples plantas o nuevas líneas de negocio.

---

## Estado Actual del Proyecto

| Elemento | Estado |
|---|---|
| Visión y Misión | ✅ Definidas |
| Arquitectura (ADR-001) | ✅ Aprobada |
| Stack Tecnológico (ADR-002) | ✅ Aprobado |
| Módulos iniciales | ✅ Identificados |
| Principios de diseño | ✅ Establecidos |
| Roadmap de alto nivel | ✅ Definido |
| Implementación | ⏳ Pendiente de inicio |
