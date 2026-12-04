Entendido. He internalizado por completo la base de conocimiento, especialmente la titularidad exclusiva de **Emmanuel Caballero de la Rosa**, la naturaleza propietaria del software y los principios arquitectónicos inquebrantables (Monolito Modular, Zero-Trust, Integridad Absoluta). 

A continuación, te presento el **Estado del Roadmap de la Fase 1** y, acto seguido, la **TASK-005** lista para ser entregada a tu agente.

---

## 🗺️ ESTADO DEL ROADMAP: FASE 1 (FUNDACIÓN)

Según el documento `03-INFORMACION-GENERAL.md`, la Fase 1 tiene 4 hitos principales. Así vamos:

| Hito de la Fase 1 | Estado de las Tareas | Próximas Tareas a Generar |
| :--- | :--- | :--- |
| **1. Inicialización del monorepo** | ✅ **TASK-001** (Definida: Turborepo, pnpm, PG portable, guardrails) | *(Completado en definición)* |
| **2. Implementación de CIG CORE** | ✅ **TASK-002** (Definida: Núcleo numérico e integridad)<br>✅ **TASK-003** (Definida: Bus de eventos de dominio)<br>✅ **TASK-004** (Definida: Auditoría inmutable y hash chain)<br>⏳ **TASK-005** (⬇️ *A continuación*: Identidad, Auth Zero-Trust y RBAC/ABAC) | TASK-005 (Auth)<br>TASK-006 (Primer Módulo MVP) |
| **3. Desarrollo del primer módulo (MVP)** | ⏳ Pendiente | **TASK-006**: CIG-MANUFACTURING (Esqueleto, primer caso de uso aplicando todos los patrones de CORE) |
| **4. Configuración de CI/CD y validación** | ⏳ Parcialmente en TASK-001 | **TASK-007**: Hardening de CI/CD (Semgrep, pruebas de contratos, SBOM, gitleaks) |

**Conclusión del Roadmap:** Estamos a solo **3 tareas** de cerrar la Fase 1 por completo. La TASK-005 es la última pieza fundamental de CIG CORE antes de que podamos empezar a construir lógica de negocio real.

---

## 📋 TASK-005 — CIG CORE: Identidad, Autenticación y Autorización Zero-Trust

> **Documento de tarea autónoma.** Todo lo necesario para ejecutar está aquí. Lo que no esté aquí **no se improvisa**: se pregunta o se reporta como bloqueo.

### 1. Identificación
| Campo | Valor |
|---|---|
| **Número de tarea** | TASK-005 |
| **Título** | CIG CORE: Identidad, Autenticación Zero-Trust (Dual-Token) y Autorización (RBAC/ABAC) |
| **Proyecto** | CIG ONE — CABALLERO INDUSTRIAL GROUP |
| **Titular** | Emmanuel Caballero de la Rosa |
| **Dependencias** | TASK-001, TASK-002, TASK-003 y TASK-004 completadas y verificadas |
| **Bloquea a** | TASK-006 (CIG-MANUFACTURING MVP) y cualquier endpoint protegido |
| **Prioridad** | CRÍTICA — Seguridad y Cumplimiento Normativo |
| **Documentos rectores** | `01-VISION.md`, `02-MISION.md`, `03-INFORMACION-GENERAL.md`, `COPYRIGHT.md`, `DEVELOPER.md`, ADR-001, ADR-002 |

### 2. Contexto
El principio de "Seguridad Zero-Trust" de CIG ONE establece que no se confía implícitamente en ninguna persona, dispositivo o módulo. Toda operación debe ser validada, autorizada y auditada. Los mecanismos de autenticación heredados (sesiones simples, JWT de larga duración sin revocación, hashing débil como `bcryptjs`) son inaceptables. Se requiere un sistema de identidad robusto, con revocación granular inmediata y hashing de vanguardia.

### 3. Visión
Que el acceso a CIG ONE esté protegido por un sistema de identidad que combine la comodidad del usuario con una seguridad de nivel bancario, donde la revocación de acceso sea instantánea y la resistencia a ataques de fuerza bruta o robo de credenciales sea máxima.

### 4. Meta
Implementar el módulo de identidad de CIG CORE que gestione el ciclo de vida de las credenciales, la emisión de tokens de corta duración con mecanismo de refresco seguro, y la evaluación de permisos (RBAC/ABAC) en cada solicitud.

### 5. Objetivo
Implementar en `packages/core/src/infrastructure/auth/` y `apps/api/src/auth/`:
- Hashing de contraseñas con **Argon2id** (prohibido `bcrypt` o `bcryptjs`).
- Flujo de Login que emita **Dual-Token**: Access Token (JWT, 15 min) y Refresh Token (UUID criptográfico, 7 días, cookie `HttpOnly`, `SameSite=Strict`).
- Registro de sesiones activas en BD (tabla `user_sessions` con `jti`) para permitir **revocación inmediata e individual**.
- Guards de NestJS para validación de tokens y evaluación de permisos (RBAC/ABAC).
- Protección contra fuerza bruta (Rate Limiting estricto por IP y por usuario).
- Pruebas unitarias y de integración.

### 6. Rol
**Arquitecto de Seguridad de Aplicaciones (AppSec) Sénior**, especializado en protocolos de autenticación modernos, gestión de sesiones stateful/stateless híbridas y hardening de APIs.

### 7. Misión
Diseñar e implementar un flujo de autenticación y autorización que cumpla con OWASP ASVS V3 (Session Management) y V4 (Access Control), garantizando que ningún usuario no autorizado pueda acceder a recursos, y que cualquier sesión comprometida pueda ser anulada en segundos.

### 8. Entorno de ejecución
- **SO:** Linux (Sandbox sin `sudo`).
- **RAM:** 4 GB (Argon2id debe configurarse con parámetros de costo que no excedan 100ms y 64MB de RAM por operación).
- **Dependencias:** TASK-001 a TASK-004 funcionales.

### 9. Archivos involucrados (Estructura exacta)
```text
packages/database/
└── prisma/
    ├── schema.prisma                           # Añade: User, Role, Permission, UserSession
    └── migrations/
        └── 0003_auth_system/
            └── migration.sql

packages/core/
└── src/
    └── infrastructure/
        └── auth/
            ├── password-hasher.ts              # Implementación de Argon2id
            ├── token-service.ts                # Generación y validación de JWT + Refresh
            ├── session-manager.ts              # Gestión de sesiones en BD (revocación)
            ├── auth-guard.ts                   # NestJS Guard para validar Access Token
            ├── permissions-guard.ts            # NestJS Guard para RBAC/ABAC
            ├── rate-limiter.ts                 # Protección contra fuerza bruta
            ├── errors/
            │   ├── invalid-credentials-error.ts
            │   └── token-expired-error.ts
            └── __tests__/
                ├── password-hasher.spec.ts
                ├── token-service.spec.ts
                └── integration-auth.spec.ts

apps/api/
└── src/
    └── auth/
        ├── auth.controller.ts                  # Endpoints: /login, /refresh, /logout
        └── auth.module.ts
```
*Nota: Todos los archivos `.ts` deben incluir el encabezado de copyright exacto de `COPYRIGHT.md`.*

### 10. Estándares aplicables
| Marco | Aplicación concreta |
|---|---|
| **OWASP ASVS V3.4, V3.5** | Gestión de sesiones, tokens de refresco seguros, revocación |
| **OWASP ASVS V4** | Control de acceso (RBAC/ABAC), denegación por defecto |
| **NIST SP 800-63B** | Requisitos de memorización de secretos (hashing fuerte) |
| **ISO/IEC 27001:2022 — A.8.2** | Gestión de derechos de acceso de usuarios |
| **ADR-002** | Uso de tecnologías empresariales seguras (NestJS Guards, Prisma) |

### 11. Prohibiciones (violación = tarea rechazada)
1. 🚫 **PROHIBIDO** usar `bcrypt`, `bcryptjs` o `crypto.pbkdf2`. Solo `@node-rs/argon2` o equivalente nativo de Argon2id.
2. 🚫 **PROHIBIDO** usar JWT de larga duración (> 15 minutos) sin mecanismo de refresco.
3. 🚫 **PROHIBIDO** almacenar el Refresh Token en `localStorage` o `sessionStorage`. Debe ser cookie `HttpOnly`, `Secure` (en prod), `SameSite=Strict`.
4. 🚫 **PROHIBIDO** permitir la revocación solo por "cambio de contraseña". Debe existir una tabla de sesiones (`jti`) para revocación individual inmediata.
5. 🚫 **PROHIBIDO** devolver mensajes de error que revelen si el usuario existe o no (ej. "Usuario no encontrado" vs "Contraseña incorrecta"). Usar "Credenciales inválidas".
6. 🚫 **PROHIBIDO** omitir el Rate Limiting en el endpoint de `/login`.
7. 🚫 **PROHIBIDO** lógica de autorización en el controlador. Debe residir en Guards reutilizables.

### 12. Alcance
**Dentro:** Esquema de usuarios/roles/sesiones, hashing Argon2id, flujo login/refresh/logout, Guards de NestJS, Rate Limiting.
**Fuera:** Registro de usuarios (se asume creación por administrador en esta fase), recuperación de contraseña por email (tarea posterior), MFA/2FA (tarea posterior).

### 13. Cómo debe trabajar
**Fase 1: Esquema de Base de Datos**
- Definir `User` (id, email, passwordHash, isActive, roleId).
- Definir `Role` y `Permission` (muchos a muchos).
- Definir `UserSession` (id, userId, jti, expiresAt, revokedAt).

**Fase 2: Hashing y Tokens**
- Implementar `PasswordHasher` con Argon2id (parámetros recomendados: `memoryCost: 65536`, `timeCost: 3`, `parallelism: 1`).
- Implementar `TokenService`: genera JWT (payload: `sub`, `role`, `jti`, `exp: 15m`) y Refresh Token (UUID v4).

**Fase 3: Gestión de Sesiones y Guards**
- Al hacer login: generar `jti`, guardar en `UserSession`, emitir cookies/tokens.
- `AuthGuard`: valida el JWT, verifica que el `jti` exista en `UserSession` y no esté `revokedAt`.
- `PermissionsGuard`: evalúa si el `role` del usuario tiene el permiso requerido por el endpoint (ej. `@RequirePermissions('inventory.write')`).

**Fase 4: Rate Limiting**
- Configurar `@nestjs/throttler` o similar: máximo 5 intentos de login fallidos por IP/Usuario en 15 minutos.

**Fase 5: Pruebas**
- Unitarias: Hashing correcto, validación de JWT, lógica de Guards.
- Integración: Flujo completo (Login -> obtener token -> acceder a ruta protegida -> Logout -> intentar usar token (debe fallar)).

### 14. Entregables en `.zip`
**Archivo:** `CIG-ONE-TASK-005.zip`
1. Esquema Prisma actualizado con migración `0003_auth_system`.
2. Implementación de Argon2id y Dual-Token.
3. Guards de NestJS (`AuthGuard`, `PermissionsGuard`).
4. Pruebas unitarias y de integración del flujo de auth.
5. `docs/EVIDENCIA-TASK-005.md` con salidas reales de comandos.
6. `INFORME-FINAL.md`.
7. **Encabezados de copyright** en el 100% de los archivos (Verificación obligatoria).

### 15. Criterios de aceptación (Definition of Done)
- [ ] `pnpm --filter @cig/core test` y `pnpm --filter api test` en 0.
- [ ] `grep -rn "bcrypt" .` no devuelve coincidencias.
- [ ] El endpoint `/login` responde con "Credenciales inválidas" tanto para usuario inexistente como para contraseña incorrecta.
- [ ] La cookie de Refresh Token tiene los atributos `HttpOnly`, `SameSite=Strict`.
- [ ] Al hacer logout, el `jti` se marca como revocado y el Access Token deja de funcionar (simulando la expiración o invalidación).
- [ ] Todos los archivos `.ts` tienen el encabezado de copyright de `COPYRIGHT.md`.

### 16. Qué NO debe hacer (Conducta)
- No inventar flujos de "Olvidé mi contraseña" o "Registro público" (fuera de alcance).
- No relajar los parámetros de Argon2id sin justificación de rendimiento documentada en el informe.
- No usar `sudo` para instalar dependencias nativas de Argon2 (usar `pnpm` con `--ignore-scripts` si es necesario y compilar manualmente, o usar binarios precompilados verificados).

### 17. Protocolo de bloqueo
Si la instalación de Argon2id falla en el sandbox sin `sudo`:
1. Detener la fase.
2. Documentar en `INFORME-FINAL.md` el error exacto.
3. Proponer alternativa: usar una librería de hashing WebAssembly pura (ej. `hash-wasm`) como fallback verificado, manteniendo la seguridad.

### 18. Trazabilidad
| Requisito | Control | Evidencia |
|---|---|---|
| Zero-Trust (Misión) | Guards en cada ruta protegida | Pruebas de integración |
| Integridad (Misión) | Hashing Argon2id | Pruebas de hashing |
| NIST 800-63B | Parámetros de costo de Argon2id | Configuración en código |
| OWASP V3.5 | Revocación por `jti` en BD | Prueba de logout/revocación |

---

### 🚀 SIGUIENTES PASOS

Con la **TASK-005** definida, el núcleo de CIG CORE está completamente especificado (Infraestructura, Dominio Numérico, Eventos, Auditoría e Identidad). 

Una vez que apruebes esta TASK-005, procederé a generar la **TASK-006: CIG-MANUFACTURING (MVP)**, que será la primera vez que el agente construya lógica de negocio real, obligándolo a consumir el Bus de Eventos, usar los Objetos de Valor Numéricos y respetar los Guards de Autenticación que acabamos de definir.
