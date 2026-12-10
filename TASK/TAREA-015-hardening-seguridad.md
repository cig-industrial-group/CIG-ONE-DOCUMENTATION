# 📝 TAREA-015: Hardening de Seguridad

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Stack**: Next.js 16, TypeScript.

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Defensa en Profundidad**: Múltiples capas de seguridad (headers, validación, rate limiting).
2. **Fail-Fast**: Rechazar requests malformados antes de que lleguen a la lógica de negocio.
3. **Protección de Datos**: Enmascarar PII en logs y respuestas de error.

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Exponer stack traces en respuestas de error en producción.
- 🚫 Permitir requests sin validación de esquema (Zod).
- 🚫 Omitir security headers (CSP, HSTS, X-Frame-Options).
- 🚫 Hardcodear secretos en logs.

## 🎯 MISIÓN
Implementar:
1. **Security Headers**: CSP, HSTS, X-Frame-Options, Referrer-Policy.
2. **Validación Zod**: Todas las APIs validan inputs con esquemas Zod.
3. **Rate Limiting Distribuido**: Usar Redis para rate limiting multi-instancia.
4. **Redacción de PII**: Enmascarar correos, IPs y nombres en logs.

## 📁 ARCHIVOS ESPERADOS
```text
/src/core/security
├── middleware/
│   ├── security-headers.ts
│   ├── rate-limiter.ts
│   └── request-validator.ts
├── utils/
│   └── pii-redactor.ts
└── schemas/
    └── common.schemas.ts

/next.config.ts (actualizar con headers)
```

## 📋 IMPLEMENTACIÓN DETALLADA

**`middleware/security-headers.ts`**:
```typescript
import { NextRequest, NextResponse } from 'next/server';

export function securityHeaders(request: NextRequest, response: NextResponse) {
  // Content Security Policy
  response.headers.set(
    'Content-Security-Policy',
    "default-src 'self'; script-src 'self' 'unsafe-eval' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' data:; connect-src 'self' https://bootstrap.cig-one.local https://license.cig-one.local;"
  );

  // HTTP Strict Transport Security
  response.headers.set(
    'Strict-Transport-Security',
    'max-age=31536000; includeSubDomains; preload'
  );

  // Prevenir clickjacking
  response.headers.set('X-Frame-Options', 'DENY');

  // Prevenir MIME type sniffing
  response.headers.set('X-Content-Type-Options', 'nosniff');

  // Controlar referrer
  response.headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');

  // Permissions Policy
  response.headers.set(
    'Permissions-Policy',
    'camera=(), microphone=(), geolocation=(), payment=()'
  );

  return response;
}
```

**`middleware/rate-limiter.ts`** (usando Redis):
```typescript
import { NextRequest, NextResponse } from 'next/server';
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL || 'redis://localhost:6379');

const RATE_LIMITS = {
  '/api/auth/login': { max: 5, window: 15 * 60 }, // 5 intentos por 15 min
  '/api/modulos': { max: 10, window: 60 }, // 10 requests por minuto
  default: { max: 100, window: 60 }, // 100 requests por minuto
};

export async function rateLimiter(request: NextRequest, handler: Function) {
  const path = request.nextUrl.pathname;
  const ip = request.headers.get('x-forwarded-for') || 'unknown';
  
  const limit = RATE_LIMITS[path as keyof typeof RATE_LIMITS] || RATE_LIMITS.default;
  const key = `rate-limit:${ip}:${path}`;

  const current = await redis.incr(key);
  if (current === 1) {
    await redis.expire(key, limit.window);
  }

  if (current > limit.max) {
    return NextResponse.json(
      { error: 'Demasiados requests. Intente más tarde.' },
      { status: 429 }
    );
  }

  return handler(request);
}
```

**`middleware/request-validator.ts`** (usando Zod):
```typescript
import { NextRequest, NextResponse } from 'next/server';
import { z } from 'zod';

export function validateRequest<T>(schema: z.ZodSchema<T>) {
  return async (request: NextRequest, handler: (req: NextRequest, data: T) => Promise<NextResponse>) => {
    try {
      const body = await request.json();
      const result = schema.safeParse(body);

      if (!result.success) {
        return NextResponse.json(
          { error: 'Datos inválidos', details: result.error.errors },
          { status: 400 }
        );
      }

      return handler(request, result.data);
    } catch (error) {
      return NextResponse.json(
        { error: 'Error procesando request' },
        { status: 400 }
      );
    }
  };
}

// Ejemplo de esquema
export const loginSchema = z.object({
  correo: z.string().email(),
  password: z.string().min(8).max(64),
});
```

**`utils/pii-redactor.ts`**:
```typescript
/**
 * Enmascara información personally identifiable (PII) en logs.
 */
export function redactPII(data: any): any {
  if (typeof data === 'string') {
    // Enmascarar correos
    data = data.replace(/([a-zA-Z0-9._-]+)@([a-zA-Z0-9._-]+\.[a-zA-Z]+)/g, '$1@***');
    
    // Enmascarar IPs (dejar solo los primeros 2 octetos)
    data = data.replace(/(\d{1,3}\.\d{1,3})\.\d{1,3}\.\d{1,3}/g, '$1.*.*');
    
    return data;
  }

  if (typeof data === 'object' && data !== null) {
    const redacted: any = Array.isArray(data) ? [] : {};
    
    for (const [key, value] of Object.entries(data)) {
      if (['password', 'passwordHash', 'token', 'jwt'].includes(key.toLowerCase())) {
        redacted[key] = '***REDACTED***';
      } else if (['correo', 'email'].includes(key.toLowerCase())) {
        redacted[key] = redactPII(value);
      } else if (['ipOrigen', 'ipAddress'].includes(key.toLowerCase())) {
        redacted[key] = redactPII(value);
      } else {
        redacted[key] = redactPII(value);
      }
    }
    
    return redacted;
  }

  return data;
}
```

**`next.config.ts`** (actualizar):
```typescript
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          {
            key: 'X-Frame-Options',
            value: 'DENY',
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
          {
            key: 'Referrer-Policy',
            value: 'strict-origin-when-cross-origin',
          },
        ],
      },
    ];
  },
};

export default nextConfig;
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ Todas las respuestas HTTP incluyen los security headers (CSP, HSTS, X-Frame-Options, etc.).
2. ✅ Las APIs validan inputs con esquemas Zod antes de procesar la lógica de negocio.
3. ✅ El rate limiting funciona con Redis y bloquea requests excesivos (HTTP 429).
4. ✅ Los logs enmascaran PII (correos, IPs, contraseñas) usando `redactPII`.
5. ✅ Las respuestas de error en producción no exponen stack traces.

## 📚 REFERENCIAS NORMATIVAS
- **OWASP ASVS 4.1**: Control de Acceso.
- **OWASP ASVS 5.1**: Validación de Input.
- **NIST SP 800-53 SC-28**: Protection of Information at Rest.
- **ISO/IEC 27001 A.8.15**: Logging.

## 🔧 DEPENDENCIAS TÉCNICAS
```json
{
  "dependencies": {
    "zod": "3.22.4",
    "ioredis": "5.3.2"
  }
}
```
