# 📝 TAREA-003: Sistema de Autenticación Criptográfica

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Stack**: Next.js 16, TypeScript, `@node-rs/argon2`, `jose`, PostgreSQL.

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Defensa en Profundidad**: Validación de credenciales en backend, hashing robusto, y sesiones con revocación explícita.
2. **Trazabilidad**: Todo intento de login (éxito o fallo) se registra en `EventoAuditoria`.
3. **Revocación Inmediata**: Si `passwordCambiadaEn` es posterior al `iat` del JWT, la sesión es inválida (ESPEC-001).

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Usar `bcrypt`, `sha256` o cualquier algoritmo que no sea `Argon2id`.
- 🚫 Almacenar el JWT en `localStorage`, `sessionStorage` o en el cuerpo de la respuesta JSON.
- 🚫 Revelar si el correo existe o no en el mensaje de error (prevenir enumeración de usuarios).
- 🚫 Omitir la validación de `passwordCambiadaEn` al verificar la sesión.

## 🎯 MISIÓN
Implementar los servicios de hash de contraseña, creación/validación de sesión JWT, y los endpoints `/api/auth/login` y `/api/auth/logout`, cumpliendo estrictamente con los parámetros de ESPEC-001 y ADR-007.

## 📁 ARCHIVOS ESPERADOS
```text
/src/core/auth
├── services/
│   ├── password.service.ts
│   └── session.service.ts
├── api/
│   ├── login/
│   │   └── route.ts
│   └── logout/
│       └── route.ts
└── types/
    └── auth.types.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA (Contratos)
**`password.service.ts`**:
```typescript
import { hash, verify } from '@node-rs/argon2';

// Parámetros EXACTOS de ESPEC-001 / ADR-013
const ARGON2_PARAMS = {
  timeCost: 3,
  memoryCost: 65536, // 64 MB
  parallelism: 4,
  hashLength: 32,
};

export async function hashPassword(password: string): Promise<string> {
  return hash(password, ARGON2_PARAMS);
}

export async function verifyPassword(password: string, hashString: string): Promise<boolean> {
  return verify(hashString, password, ARGON2_PARAMS);
}
```

**`session.service.ts`** (Extracto de validación con revocación):
```typescript
import { jwtVerify, SignJWT } from 'jose';
import { prisma } from '@/lib/prisma';
import { cookies } from 'next/headers';

const JWT_SECRET = new TextEncoder().encode(process.env.JWT_SECRET!);

export async function createSession(usuarioId: string, ipOrigen: string) {
  const token = await new SignJWT({ usuarioId })
    .setProtectedHeader({ alg: 'HS256' })
    .setIssuedAt()
    .setExpirationTime('24h')
    .sign(JWT_SECRET);

  // Nota: En Next.js 15+, cookies() es asíncrono. Ajustar según versión final.
  (await cookies()).set('session_token', token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'strict',
    maxAge: 60 * 60 * 24, // 24 horas
    path: '/',
  });

  return token;
}

export async function validateSession(): Promise<{ usuarioId: string } | null> {
  const cookieStore = await cookies();
  const token = cookieStore.get('session_token')?.value;
  if (!token) return null;

  try {
    const { payload } = await jwtVerify(token, JWT_SECRET);
    const usuarioId = payload.usuarioId as string;

    // Validar revocación por cambio de contraseña (ESPEC-001)
    const usuario = await prisma.usuario.findUnique({
      where: { id: usuarioId },
      select: { passwordCambiadaEn: true, activo: true },
    });

    if (!usuario || !usuario.activo) return null;
    
    // Si el token fue emitido antes del último cambio de contraseña, es inválido
    const tokenIssuedAt = (payload.iat || 0) * 1000;
    if (tokenIssuedAt < usuario.passwordCambiadaEn.getTime()) {
      return null; // Sesión revocada
    }

    return { usuarioId };
  } catch {
    return null;
  }
}
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ `hashPassword` genera un string que comienza con `$argon2id$` y contiene `m=65536,t=3,p=4`.
2. ✅ `POST /api/auth/login` con credenciales correctas retorna 200 y establece la cookie `session_token` con los atributos `httpOnly`, `secure`, `sameSite=strict`.
3. ✅ `POST /api/auth/login` con credenciales incorrectas retorna 401 con el mensaje exacto: `{ "error": "Credenciales inválidas" }`.
4. ✅ Si un usuario cambia su contraseña, cualquier sesión activa anterior (con `iat` < `passwordCambiadaEn`) es rechazada por `validateSession`.

## 📚 REFERENCIAS NORMATIVAS
- **ADR-007**: Sesiones JWT en Cookies httpOnly.
- **ADR-013**: Stack Tecnológico (Argon2id).
- **ESPEC-001**: Modelo `Usuario` (campo `passwordCambiadaEn`).
- **NIST SP 800-63B §5.1.1.2**: Argon2id para memorized secrets.
- **OWASP ASVS 3.3.1**: Gestión de sesiones segura.

## 🔧 DEPENDENCIAS TÉCNICAS
```json
{
  "dependencies": {
    "@node-rs/argon2": "1.8.3",
    "jose": "5.2.2"
  }
}
```
