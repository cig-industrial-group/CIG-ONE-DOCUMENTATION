# ESPEC-001: Esquema de Base de Datos del Core

## Propósito

Definir el modelo de datos completo del Core de CIG ONE, incluyendo tablas, campos, tipos, restricciones, índices y justificación de cada decisión.

## Principios de Diseño

1. **Integridad impuesta por el motor:** PostgreSQL valida tipos, restricciones y dominios.
2. **Referencias suaves + snapshots:** Las tablas transaccionales no usan FK hacia entidades de negocio.
3. **Integridad numérica exacta:** Solo `NUMERIC` nativo (Decimal en Prisma).
4. **Auditoría completa:** Toda operación crítica queda registrada en `EventoAuditoria`.
5. **Fail-Fast:** El sistema no arranca si el esquema es inválido.

## Modelo Entidad-Relación (Resumen)

```text
┌─────────────────┐       ┌─────────────────┐
│ Configuracion   │       │ Rol             │
├─────────────────┤       ├─────────────────┤
│ clave (PK)      │       │ id (PK)         │
│ valor (JSON)    │       │ clave (UNIQUE)  │
│ actualizadoEn   │       │ nombre          │
└─────────────────┘       │ nombreEn        │
                          │ descripcion     │
                          │ permisos (JSON) │
                          │ sistema         │
                          └────────┬────────┘
                                   │ 1
                                   │
                                   │ N
                          ┌────────┴────────┐
                          │ Usuario         │
                          ├─────────────────┤
                          │ id (PK)         │
                          │ nombre          │
                          │ correo (UNIQUE) │
                          │ passwordHash    │
                          │ rolId (FK)      │
                          │ activo          │
                          │ debeCambiarPass │
                          │ passwordCambiada│
                          │ ultimoAcceso    │
                          └────────┬────────┘
                                   │
                                   │ referencia suave
                                   │
┌─────────────────┐       ┌────────┴────────┐
│ Licencia        │       │ EventoAuditoria │
├─────────────────┤       ├─────────────────┤
│ id (PK)         │       │ id (PK)         │
│ clave (UNIQUE)  │       │ tipo            │
│ empresa         │       │ descripcion     │
│ tipo            │       │ datos (JSON)    │
│ modulos (JSON)  │       │ usuarioId       │
│ fechaInicio     │       │ usuarioNombre   │
│ fechaExpiracion │       │ ipOrigen        │
│ jwtFirmado      │       │ createdAt       │
│ fingerprint     │       └─────────────────┘
│ activa          │
│ ultimaValidacion│       ┌─────────────────┐
│ intentosFallidos│       │ SecuenciaFolio  │
└─────────────────┘       ├─────────────────┤
                          │ id (PK)         │
┌─────────────────┐       │ clave (UNIQUE)  │
│ ModuloInstalado │       │ ultimo (INT)    │
├─────────────────┤       │ actualizadoEn   │
│ id (PK)         │       └─────────────────┘
│ clave (UNIQUE)  │
│ nombre          │       ┌─────────────────┐
│ version         │       │ Papelera        │
│ rutaInstalacion │       ├─────────────────┤
│ hashIntegridad  │       │ id (PK)         │
│ firmaValida     │       │ entidad         │
│ activo          │       │ entidadId       │
│ instaladoEn     │       │ identificador   │
│ actualizadoEn   │       │ nombre          │
└─────────────────┘       │ datos (JSON)    │
                          │ estado          │
                          │ usuarioId       │
                          │ usuarioNombre   │
                          │ eliminadoEn     │
                          │ expiraEn        │
                          │ restauradoEn    │
                          │ restauradoPor   │
                          │ purgadoEn       │
                          │ purgadoPor      │
                          └─────────────────┘
```

## Esquema Prisma Completo

```prisma
// ═══════════════════════════════════════════════════════
// CIG ONE - CORE
// Esquema de base de datos del Core (cascarón base)
// Versión: 1.0.0
// Motor: PostgreSQL 16+
// ═══════════════════════════════════════════════════════

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ═══════════════════════════════════════════════════════
// MÓDULO: AUTENTICACIÓN Y AUTORIZACIÓN
// Cumplimiento: OWASP ASVS 3.x, NIST SP 800-63B
// ═══════════════════════════════════════════════════════

model Rol {
  id          String    @id @default(cuid())
  clave       String    @unique // ADMIN_SISTEMA, OPERADOR_ALMACEN, INSPECTOR_CALIDAD, etc.
  nombre      String    // Nombre visible en español
  nombreEn    String    // Nombre visible en inglés
  descripcion String?
  permisos    String    // JSON: ["core.usuarios.ver", "manufacturing.almacen.gestionar"]
  sistema     Boolean   @default(false) // Los roles de sistema no se pueden eliminar
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
  usuarios    Usuario[]

  @@index([clave])
}

model Usuario {
  id                    String    @id @default(cuid())
  nombre                String
  correo                String    @unique
  passwordHash          String    // Argon2id hash (formato: $argon2id$v=19$m=65536,t=3,p=4$...)
  rolId                 String
  activo                Boolean   @default(true)
  debeCambiarPassword   Boolean   @default(false) // true para usuarios recién creados

  /// Momento del último cambio de contraseña.
  /// Toda sesión cuyo `iat` sea anterior a esta marca queda revocada.
  /// Cumplimiento: OWASP ASVS 3.3.1, NIST SP 800-63B §7.1
  passwordCambiadaEn    DateTime  @default(now())

  ultimoAcceso          DateTime?
  createdAt             DateTime  @default(now())
  updatedAt             DateTime  @updatedAt

  rol                   Rol       @relation(fields: [rolId], references: [id])

  @@index([correo])
  @@index([rolId])
  @@index([activo])
}

// ═══════════════════════════════════════════════════════
// MÓDULO: LICENCIAS
// Cumplimiento: ISO 27001 A.8.15, NIST SP 800-53 SC-28
// ═══════════════════════════════════════════════════════

model Licencia {
  id                      String    @id @default(cuid())
  clave                   String    @unique // LIC-2026-ABC123-XYZ789
  empresa                 String    // Razón social del cliente
  tipo                    String    // DEMO | TRIAL | LIFETIME | SUSCRIPCION
  modulos                 String    // JSON: ["manufacturing", "iqc", "supply"]
  fechaInicio             DateTime
  fechaExpiracion         DateTime? // null si tipo = LIFETIME
  jwtFirmado              String    // JWT completo firmado por el servidor de licencias
  fingerprint             String    // Hash único de la instalación (hostname + MAC + ID)
  activa                  Boolean   @default(true)
  ultimaValidacion        DateTime? // Último intento de validación (éxito o fallo)
  ultimaValidacionExitosa DateTime? // Última validación exitosa (para grace period)
  intentosFallidos        Int       @default(0) // Contador de fallos consecutivos
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  @@index([clave])
  @@index([activa])
  @@index([ultimaValidacionExitosa])
}

// ═══════════════════════════════════════════════════════
// MÓDULO: MÓDULOS INSTALADOS
// Cumplimiento: OWASP ASVS 5.3, NIST SP 800-53 CM-5
// ═══════════════════════════════════════════════════════

model ModuloInstalado {
  id              String    @id @default(cuid())
  clave           String    @unique // manufacturing, iqc, supply, etc.
  nombre          String    // Nombre visible del módulo
  version         String    // Versión semántica (ej: 1.2.3)
  rutaInstalacion String    // Ruta absoluta: modulos-activos/manufacturing
  hashIntegridad  String    // SHA-256 del paquete descargado
  firmaValida     Boolean   @default(true) // false si la firma criptográfica falló
  activo          Boolean   @default(true)
  instaladoEn     DateTime  @default(now())
  actualizadoEn   DateTime  @updatedAt

  @@index([clave])
  @@index([activo])
}

// ═══════════════════════════════════════════════════════
// MÓDULO: CONFIGURACIÓN
// Cumplimiento: ISO 27001 A.8.15
// ═══════════════════════════════════════════════════════

model Configuracion {
  clave         String    @id // BOOTSTRAP_CONFIG, LICENCIA_GRACE_PERIOD, etc.
  valor         String    // JSON con el valor de configuración
  actualizadoEn DateTime  @updatedAt
}

// ═══════════════════════════════════════════════════════
// MÓDULO: AUDITORÍA
// Cumplimiento: ISO 27001 A.8.29, NIST SP 800-53 AU-2
// ═══════════════════════════════════════════════════════

model EventoAuditoria {
  id            String    @id @default(cuid())
  tipo          String    // LOGIN_EXITOSO, LOGIN_FALLIDO, MODULO_DESCARGADO, etc.
  descripcion   String    // Descripción legible del evento
  datos         String?   // JSON con detalles específicos (IP, user-agent, etc.)
  usuarioId     String?   // Referencia suave (sin FK)
  usuarioNombre String?   // Snapshot del nombre del usuario
  ipOrigen      String?   // IP desde la cual se realizó la acción
  createdAt     DateTime  @default(now())

  @@index([tipo])
  @@index([createdAt])
  @@index([usuarioId])
}

// ═══════════════════════════════════════════════════════
// MÓDULO: FOLIOS MONOTÓNICOS
// Cumplimiento: ISO 9001 §7.5, NIST SP 800-53 AU-2
// ═══════════════════════════════════════════════════════

model SecuenciaFolio {
  id            String    @id @default(cuid())
  clave         String    @unique // Serie: prefijo-fecha (ej: SAL-20261204)
  ultimo        Int       // Último número emitido en la serie
  actualizadoEn DateTime  @updatedAt

  @@index([clave])
}

// ═══════════════════════════════════════════════════════
// MÓDULO: PAPELERA
// Cumplimiento: ISO 9001 §7.5, NIST SP 800-53 AU-2
// ═══════════════════════════════════════════════════════

model Papelera {
  id              String    @id @default(cuid())
  entidad         String    // USUARIO | ROL | CONFIGURACION (entidades del Core)
  entidadId       String    // ID original de la entidad
  identificador   String    // Clave/correo/nombre que sobrevive a la purga
  nombre          String    // Nombre visible de la entidad
  datos           String?   // JSON con snapshot completo (null tras purga)
  estado          String    @default("EN_PAPELERA") // EN_PAPELERA | RESTAURADO | PURGADO
  usuarioId       String?   // Referencia suave (quién eliminó)
  usuarioNombre   String?   // Snapshot del nombre
  eliminadoEn     DateTime  @default(now())
  expiraEn        DateTime  // eliminadoEn + 30 días
  restauradoEn    DateTime?
  restauradoPor   String?   // Snapshot de quién restauró
  purgadoEn       DateTime?
  purgadoPor      String?   // Snapshot de quién purgó

  @@index([estado, expiraEn])
  @@index([entidad])
  @@index([eliminadoEn])
}
```

## Justificación de Decisiones de Diseño

### 1. ¿Por qué `passwordHash` es String y no un tipo especializado?

- **Razón:** Argon2id genera hashes con formato `$argon2id$v=19$m=65536,t=3,p=4$<salt>$<hash>`.
- **Ventaja:** El formato incluye todos los parámetros necesarios para verificar el hash, permitiendo rotación de algoritmos sin migrar datos.
- **Cumplimiento:** OWASP ASVS 2.4.3.

### 2. ¿Por qué `permisos` es JSON y no una tabla relacional?

- **Razón:** Los permisos son un conjunto pequeño (10-50 por rol) que se lee en cada request.
- **Ventaja:** Una sola consulta para obtener todos los permisos de un usuario (no N consultas).
- **Cumplimiento:** NIST SP 800-53 AC-3.

### 3. ¿Por qué `fingerprint` en Licencia?

- **Razón:** Previene la copia de la licencia a otro servidor.
- **Implementación:** Hash SHA-256 de hostname + MAC address + ID de instalación.
- **Cumplimiento:** ISO 27001 A.8.15.

### 4. ¿Por qué `jwtFirmado` en lugar de solo los claims?

- **Razón:** Permite validar la firma criptográfica sin necesidad de consultar al servidor de licencias.
- **Ventaja:** El Core puede validar la licencia offline (dentro del grace period) verificando la firma con la clave pública embebida.
- **Cumplimiento:** NIST SP 800-53 SC-28.

### 5. ¿Por qué `ModuloInstalado` tiene `firmaValida`?

- **Razón:** Si la validación de firma falla (ej.: clave pública rotada), el módulo queda marcado pero no se elimina.
- **Ventaja:** Permite auditoría y diagnóstico sin perder el módulo instalado.
- **Cumplimiento:** OWASP ASVS 5.3.

## Índices y Performance

| Tabla           | Índice                    | Propósito                        |
| --------------- | ------------------------- | -------------------------------- |
| Usuario         | `correo`                  | Login rápido por correo          |
| Usuario         | `rolId`                   | Consulta de usuarios por rol     |
| Usuario         | `activo`                  | Filtrado de usuarios activos     |
| Licencia        | `clave`                   | Búsqueda por clave de licencia   |
| Licencia        | `activa`                  | Filtrado de licencias activas    |
| Licencia        | `ultimaValidacionExitosa` | Cálculo de grace period          |
| ModuloInstalado | `clave`                   | Búsqueda por clave de módulo     |
| ModuloInstalado | `activo`                  | Filtrado de módulos activos      |
| EventoAuditoria | `tipo`                    | Filtrado por tipo de evento      |
| EventoAuditoria | `createdAt`               | Rango de fechas                  |
| EventoAuditoria | `usuarioId`               | Auditoría por usuario            |
| Papelera        | `estado, expiraEn`        | Limpieza automática de expirados |
| Papelera        | `entidad`                 | Filtrado por tipo de entidad     |

## Migraciones y Versionado

- Cada cambio al esquema se realiza mediante migraciones versionadas de Prisma.
- Las migraciones se aplican automáticamente en `deploy.sh` y `setup.sh`.
- El historial de migraciones queda registrado en `_prisma_migrations`.
- **Regla:** Nunca modificar una migración aplicada. Siempre crear una nueva.

## Cumplimiento Normativo

- **ISO/IEC 27001 A.8.15:** Integridad de datos impuesta por el motor de BD.
- **NIST SP 800-53 SI-10:** Validación e integridad de la información.
- **OWASP ASVS 2.4.3:** Almacenamiento seguro de contraseñas (Argon2id).
- **OWASP ASVS 4.1:** Control de acceso granular (permisos JSON).
