# TASK-002: Esquema de Prisma + Migración + Seed Seguro

**Proyecto:** CIG ONE · **Fase 1:** Fundación del Core

---

## 1. Contexto del Proyecto

- **Nombre:** CIG ONE
- **Visión:** Ecosistema empresarial modular para manufactura industrial con arquitectura Core + Módulos Descargables
- **Modelo:** Licenciamiento por módulos (perpetuo/suscripción) con validación online + grace period de 72 h
- **Arquitectura:** Core (cascarón base) + módulos independientes descargables desde GitHub Releases

**Stack tecnológico:** Next.js 16 (App Router), React 19, TypeScript estricto, Prisma, PostgreSQL 16+, Tailwind CSS 4, shadcn/ui, @node-rs/argon2, jose, React Query, Bun.

## 2. Principios Fundamentales

1. **Fail-Fast:** si una validación crítica falla, el sistema se niega a operar.
2. **Defensa en profundidad:** validación criptográfica en cada capa.
3. **SOLID:** SRP, OCP, LSP, ISP y DIP aplicados rigurosamente.
4. **Trazabilidad absoluta:** registros inmutables y auditoría completa.
5. **Integridad numérica:** `NUMERIC` nativo de PostgreSQL (`Decimal` en Prisma); prohibido Float/Double.
6. **Folios monotónicos:** series que jamás se reutilizan.
7. **Referencias suaves + snapshots:** sin FK hacia entidades de negocio; el historial sobrevive a las eliminaciones.
8. **Papelera de tres niveles:** desactivar, papelera 30 días, purga definitiva.

## 3. Prohibiciones Absolutas

- Usar Float/Double para cantidades (solo Decimal/NUMERIC).
- Foreign Keys hacia entidades de negocio (usar referencias suaves con UUIDs).
- Hardcodear contraseñas en el seed (usar generación criptográfica).
- Permitir operaciones UPDATE/DELETE en la tabla de auditoría.
- Usar tipos de dato inexactos para valores monetarios.

## 4. Misión

Definir el esquema de base de datos del Core en Prisma, implementando integridad numérica exacta, referencias suaves, papelera de tres niveles y un seed seguro que genere un usuario administrador con contraseña aleatoria criptográficamente segura.

## 5. Archivos Esperados

```
/prisma
├── schema.prisma
├── migrations/
│   └── 0001_init/
│       └── migration.sql
└── seed.ts
```

## 6. Modelos Requeridos en `schema.prisma`

```prisma
// Usuario del sistema
model User {
  id                      String    @id @default(cuid())
  email                   String    @unique
  passwordHash            String
  fullName                String
  roleId                  String
  requiresPasswordChange  Boolean   @default(true)
  isActive                Boolean   @default(true)
  deletedAt               DateTime?
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  // Referencias suaves (sin FK)
  role                    Role      @relation(fields: [roleId], references: [id])
}

// Rol del sistema
model Role {
  id          String    @id @default(cuid())
  name        String    @unique
  description String?
  permissions String[]  // Array de strings: ["users.read", "users.write", ...]
  isSystem    Boolean   @default(false)
  isActive    Boolean   @default(true)
  deletedAt   DateTime?
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt

  users       User[]
}

// Sesión activa
model Session {
  id          String    @id @default(cuid())
  userId      String
  token       String    @unique
  ipAddress   String
  userAgent   String
  expiresAt   DateTime
  revokedAt   DateTime?
  createdAt   DateTime  @default(now())

  user        User      @relation(fields: [userId], references: [id])
}

// Ledger de auditoría (inmutable)
model AuditLog {
  id          String   @id @default(cuid())
  userId      String?
  action      String   // "USER_LOGIN", "PERMISSION_DENIED", "LICENSE_EXPIRED"
  resource    String?  // "user:123", "module:manufacturing"
  metadata    Json?    // Información adicional contextual
  ipAddress   String
  timestamp   DateTime @default(now())

  // NO permitir UPDATE ni DELETE a nivel de aplicación
}

// Configuración del sistema (bootstrap)
model SystemConfig {
  id          String   @id @default(cuid())
  key         String   @unique
  value       String
  updatedAt   DateTime @updatedAt
}

// Licencia del sistema
model License {
  id              String    @id @default(cuid())
  licenseKey      String    @unique
  companyName     String
  activatedAt     DateTime  @default(now())
  expiresAt       DateTime?
  lastValidatedAt DateTime?
  isValid         Boolean   @default(true)
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt
}

// Módulos instalados
model InstalledModule {
  id              String   @id @default(cuid())
  moduleName      String   @unique
  version         String
  installedAt     DateTime @default(now())
  isActive        Boolean  @default(true)
  checksum        String   // SHA-256 del artefacto
  signature       String   // Firma ECDSA P-256
}

// Series de folios monotónicos
model FolioSeries {
  id          String   @id @default(cuid())
  seriesName  String   @unique // "INVOICE", "PURCHASE_ORDER"
  prefix      String   // "INV-2026-"
  lastNumber  Int      @default(0)
  isActive    Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

## 7. Criterios de Aceptación

1. Todos los campos monetarios o de cantidad usan `Decimal` (mapeado a `NUMERIC` en PostgreSQL).
2. `deletedAt` (`DateTime?`) e `isActive` (`Boolean`) en los modelos que requieren papelera.
3. **Cero** Foreign Keys hacia entidades de negocio críticas (solo `User→Role` es permitido).
4. `AuditLog` sin operaciones UPDATE/DELETE permitidas (solo INSERT).
5. El seed genera un usuario admin con:
   - Email: `admin@cig-one.local`
   - Contraseña generada criptográficamente con `crypto.randomBytes(16).toString('base64')`
   - `requiresPasswordChange: true`
   - Rol `SUPER_ADMIN` con todos los permisos
6. El seed imprime la contraseña generada en consola (solo una vez, durante el setup inicial).
7. La migración se ejecuta sin errores: `bunx prisma migrate dev --name init`.
8. El seed se ejecuta sin errores: `bunx prisma db seed`.
9. `AuditLog` tiene índice en `timestamp` y `userId`.

## 8. Referencias Normativas

- **ADR-004:** Folios monotónicos
- **ADR-006:** Integridad numérica exacta (NUMERIC nativo)
- **ADR-008:** Referencias suaves + snapshots
- **ADR-010:** Papelera de tres niveles
- **ADR-011:** Setup inicial con usuario por defecto
- **NIST SP 800-63B §5.1.1.2:** Memorized secrets (generación criptográfica)

## 9. Dependencias Técnicas

```json
{
  "dependencies": {
    "@prisma/client": "^5.8.0",
    "prisma": "^5.8.0"
  }
}
```

---

## 10. Resultado de Auditoría (rama `feat/tarea-003-autenticacion-criptografica`, 2026-12-08)

> Revisión estática; no se ejecutaron la migración ni el seed (no hay base de datos disponible en la auditoría).

**Veredicto: cumple en lo esencial; hay desviaciones de nombres y de modelo respecto al texto de la tarea.**

| # | Criterio | Estado | Observación |
|---|---|---|---|
| 1 | `Decimal` / sin Float | Cumple | No hay `Float` ni `Double`; el Core aún no tiene campos monetarios ni de cantidad |
| 2 | `deletedAt` + `isActive` | Cumple | Presentes en `Rol`, `Usuario`, `Licencia`, `ModuloInstalado`; existe además la tabla `Papelera` |
| 3 | Cero FK | Cumple | Ningún `@relation` ni `REFERENCES`; `Usuario→Rol` también es referencia suave (más estricto que el spec) |
| 4 | Ledger inmutable | Cumple | Trigger en la migración rechaza `UPDATE` y `DELETE` en `EventoAuditoria` |
| 5 | Seed admin | Parcial | Aleatorio con `randomBytes` (18 bytes) y `requiresPasswordChange = true`; correo `admin@cig.local` (spec: `admin@cig-one.local`); rol `ADMIN_SISTEMA` (spec: `SUPER_ADMIN`) |
| 6 | Contraseña una sola vez | Cumple | Banner en consola, y opcionalmente archivo con permisos 600; no se guarda en auditoría |
| 7 | Migración | No verificado | Existe `20261208000000_core_init` con CHECKs y trigger |
| 8 | Seed | No verificado | Idempotente y Fail-Fast según el código |
| 9 | Índices de auditoría | Cumple | `tipo`, `createdAt`, `usuarioId` |

**Desviaciones y puntos a revisar**

- Modelos en español (`Usuario`, `Rol`, `EventoAuditoria`, `Licencia`, etc.) y **sin tabla `Session`**.
- Prisma 7 con adaptador `@prisma/adapter-pg` (el spec indicaba Prisma 5.8).
- El seed escribe `credenciales-iniciales.txt` con `flag: "wx"`: si un seed anterior falló tras escribirlo, el reintento falla con `EEXIST`.
- Confirmar contra `especificaciones/` (ESPEC-001, ESPEC-003, ADR-011) cuál es el nombre vigente del correo y del rol del administrador.
