# TASK-003: Sistema de Autenticación Criptográfica

**Proyecto:** CIG ONE · **Fase 1:** Fundación del Core
---

## 1. Contexto del Proyecto

- **Nombre:** CIG ONE
- **Visión:** Ecosistema empresarial modular para manufactura industrial con arquitectura Core + Módulos Descargables
- **Modelo:** Licenciamiento por módulos (perpetuo/suscripción) con validación online + grace period de 72 h
- **Arquitectura:** Core (cascarón base) + módulos independientes descargables desde GitHub Releases

**Stack tecnológico:** Next.js 16 (App Router), React 19, TypeScript estricto, Prisma, PostgreSQL 16+, @node-rs/argon2, jose, Bun.

## 2. Principios Fundamentales

1. **Fail-Fast:** si una validación crítica falla, el sistema se niega a operar.
2. **Defensa en profundidad:** validación criptográfica en cada capa.
3. **Integridad de credenciales:** hash robusto con Argon2id y almacenamiento seguro de sesiones.
4. **Trazabilidad absoluta:** cada intento de login (éxito o fallo) se registra en auditoría.

## 3. Prohibiciones Absolutas

- Usar bcrypt o cualquier otro algoritmo de hash (solo Argon2id).
- Almacenar JWT en `localStorage` o `sessionStorage` (solo cookies `httpOnly`).
- Retornar mensajes de error que revelen si el usuario existe o no.
- Permitir sesiones sin expiración.
- Omitir la validación de fuerza bruta (rate limiting).

## 4. Misión

Implementar el flujo completo de autenticación: login, logout, validación de sesión y revocación. Usar Argon2id para el hash de contraseñas con parámetros específicos, JWT para los tokens de sesión almacenados en cookies `httpOnly`, y registrar todos los eventos en el ledger de auditoría.

## 5. Archivos Esperados

```
/src/core/auth
├── services/
│   ├── password.service.ts
│   ├── session.service.ts
│   └── auth.service.ts
├── middleware/
│   └── auth-guard.ts
└── api/
    ├── login/
    │   └── route.ts
    ├── logout/
    │   └── route.ts
    └── validate-session/
        └── route.ts
```

## 6. Implementación Detallada

### `password.service.ts`

```typescript
import { hash, verify } from '@node-rs/argon2';

const ARGON2_PARAMS = {
  timeCost: 3,
  memoryCost: 65536, // 64 MB
  parallelism: 4,
  hashLength: 32,
};

export async function hashPassword(password: string): Promise<string> {
  return hash(password, ARGON2_PARAMS);
}

export async function verifyPassword(
  password: string,
  hash: string
): Promise<boolean> {
  return verify(hash, password, ARGON2_PARAMS);
}
```

### `session.service.ts`

```typescript
import { SignJWT, jwtVerify } from 'jose';
import { prisma } from '@/lib/prisma';
import { cookies } from 'next/headers';

const JWT_SECRET = new TextEncoder().encode(process.env.JWT_SECRET!);
const SESSION_DURATION = 24 * 60 * 60; // 24 horas en segundos

export async function createSession(userId: string, ipAddress: string, userAgent: string) {
  const token = await new SignJWT({ userId })
    .setProtectedHeader({ alg: 'HS256' })
    .setIssuedAt()
    .setExpirationTime(`${SESSION_DURATION}s`)
    .sign(JWT_SECRET);

  const expiresAt = new Date(Date.now() + SESSION_DURATION * 1000);

  await prisma.session.create({
    data: {
      userId,
      token,
      ipAddress,
      userAgent,
      expiresAt,
    },
  });

  cookies().set('session_token', token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'strict',
    expires: expiresAt,
    path: '/',
  });

  return token;
}

export async function validateSession(token: string) {
  try {
    const { payload } = await jwtVerify(token, JWT_SECRET);

    const session = await prisma.session.findUnique({
      where: { token, revokedAt: null },
      include: { user: true },
    });

    if (!session || session.expiresAt < new Date()) {
      return null;
    }

    return session.user;
  } catch {
    return null;
  }
}

export async function revokeSession(token: string, userId: string) {
  await prisma.session.update({
    where: { token },
    data: { revokedAt: new Date() },
  });

  cookies().delete('session_token');
}
```

## 7. Criterios de Aceptación

1. Hash de contraseñas con `@node-rs/argon2` y parámetros exactos: `timeCost=3`, `memoryCost=65536`, `parallelism=4`.
2. JWT con la librería `jose` y algoritmo HS256.
3. JWT almacenado exclusivamente en cookies `httpOnly`, `Secure` (en producción), `SameSite=Strict`.
4. Duración de sesión: 24 horas exactas.
5. Endpoint `/api/auth/login`:
   - Valida credenciales.
   - Crea la sesión en BD.
   - Establece la cookie `httpOnly`.
   - Registra el evento `USER_LOGIN_SUCCESS` o `USER_LOGIN_FAILED` en auditoría.
   - **No** revela si el usuario existe (mensaje genérico: "Credenciales inválidas").
6. Endpoint `/api/auth/logout`:
   - Revoca la sesión en BD (setea `revokedAt`).
   - Elimina la cookie.
   - Registra el evento `USER_LOGOUT` en auditoría.
7. Middleware `auth-guard.ts`:
   - Valida la cookie de sesión en cada request protegido.
   - Retorna 401 si la sesión es inválida o expiró.
   - Adjunta el objeto `user` al request para uso posterior.
8. Rate limiting: máximo 5 intentos de login por IP en 15 minutos (memoria o Redis).
9. Todos los eventos críticos registrados en `AuditLog`.

## 8. Referencias Normativas

- **ADR-007:** Sesiones JWT en cookies `httpOnly`
- **ADR-013:** Stack tecnológico (Argon2id)
- **NIST SP 800-63B §5.1.1.2:** Argon2id para memorized secrets
- **NIST SP 800-63B §7.1:** Revocación de sesiones
- **OWASP ASVS 3.3.1:** Gestión de sesiones segura
- **OWASP ASVS 7.1:** Autenticación general

## 9. Dependencias Técnicas

```json
{
  "dependencies": {
    "@node-rs/argon2": "^1.8.0",
    "jose": "^5.2.0"
  }
}
```

---

## 10. Resultado de Auditoría (rama `feat/tarea-003-autenticacion-criptografica`, 2026-12-08)

> Revisión estática; no se ejecutaron pruebas ni se levantó la aplicación.

**Veredicto: parcial.** La criptografía está bien implementada; faltan la sesión persistida en BD y la revocación real en logout.

| # | Criterio | Estado | Observación |
|---|---|---|---|
| 1 | Argon2id 65536/3/4 | Cumple | `outputLen: 32` y verificación del prefijo PHC `$argon2id$v=19$m=65536,t=3,p=4$` |
| 2 | JWT HS256 con `jose` | Cumple | Fija `algorithms`, emisor y audiencia; exige secreto de al menos 32 bytes |
| 3 | Cookie segura | Cumple | `httpOnly`, `secure` en producción, `sameSite: strict`; nombre `session` |
| 4 | 24 horas | Cumple | `DURACION_SESION_SEGUNDOS = 86400` para JWT y cookie |
| 5 | Login | Parcial | Mensaje genérico y auditoría correctos; **no crea sesión en BD**; eventos `LOGIN_EXITOSO` / `LOGIN_FALLIDO` (nombres distintos al spec) |
| 6 | Logout | No cumple | Solo borra la cookie y audita (`LOGOUT_EXITOSO`); no hay `revokedAt` porque no existe tabla `Session` |
| 7 | Guard | Parcial | Devuelve 401 sin caché, pero **no adjunta `user`** a la petición |
| 8 | Rate limit | Cumple con reservas | 5 por IP en 15 min y 10 por correo en 1 h, en memoria |
| 9 | Auditoría | Cumple | Login exitoso/fallido, rate limit, cuenta inactiva y logout |

**Riesgos de seguridad detectados**

1. **Sin revocación por sesión:** el JWT es sin estado; un token copiado sigue válido hasta 24 h tras el logout. Solo se invalida al cambiar contraseña, rol o permisos, o desactivar al usuario.
2. **Bypass en `src/proxy.ts`:** cualquier ruta que termine en `.json`, `.js`, `.css` o `.png` omite la autenticación (p. ej. un futuro `/api/algo.json`).
3. **Timing:** si el usuario no existe se responde sin ejecutar Argon2, lo que permite enumerar correos por tiempo de respuesta.
4. **IP falsificable:** el rate limit confía en el primer valor de `x-forwarded-for`, que el cliente puede inventar sin un proxy confiable.
5. **Bloqueo a terceros:** el límite por correo permite que un atacante bloquee a un usuario legítimo durante una hora.
6. **Rate limit en memoria:** no sirve con varias instancias, se reinicia con el proceso y expulsa las claves más antiguas al llegar a 20,000.
7. **Cambio de contraseña inicial no forzado:** el guard no revisa `requiresPasswordChange`.
8. **Fail-Fast tardío:** `AUTH_SECRET` se valida en el primer uso; `src/instrumentation.ts` (citado en `.env.example`) no existe.
9. **Cobertura de pruebas:** solo hay pruebas de Argon2, JWT y rate limit; faltan pruebas de rutas, flags de cookie y auditoría.

**Acciones recomendadas (por prioridad)**

1. Corregir el bypass por extensión en `proxy.ts`.
2. Decidir el modelo de sesión: tabla `Session` con `revokedAt`, o lista de revocación (`jti`) sobre el JWT.
3. Adjuntar el usuario autenticado en el guard (por ejemplo vía cabeceras internas o un helper `obtenerSesion`).
4. Ejecutar Argon2 contra un hash señuelo cuando el usuario no exista.
5. Tomar la IP solo de un proxy confiable y mover el rate limit a Redis.
6. Crear `src/instrumentation.ts` con la validación de `AUTH_SECRET` al arranque.
7. Confirmar contra `especificaciones/` (ESPEC-002, ESPEC-005, ADR-007) cuáles desviaciones son intencionales.
