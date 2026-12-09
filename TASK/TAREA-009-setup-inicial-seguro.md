# 📝 TAREA-009: Flujo de Setup Inicial Seguro

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Visión**: Ecosistema empresarial modular para manufactura industrial.
- **Stack**: Next.js 16, React 19, TypeScript, Prisma, `@node-rs/argon2`.

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Seguridad por Diseño**: El primer acceso al sistema fuerza un cambio de contraseña, eliminando el riesgo de credenciales por defecto conocidas.
2. **Política Alineada a NIST 800-63B**: Sin reglas de composición arbitrarias (mayúsculas/números/símbolos obligatorios). En su lugar: longitud mínima, verificación contra listas de secretos comprometidos, y sin truncamiento.
3. **Revocación Inmediata**: Al cambiar la contraseña, se actualiza `passwordCambiadaEn`, invalidando todas las sesiones anteriores (ESPEC-001).

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Exigir reglas de composición de contraseña (NIST 800-63B §5.1.1.2 lo desaconseja explícitamente).
- 🚫 Permitir que el usuario omita el cambio de contraseña si `debeCambiarPassword` es `true`.
- 🚫 Aceptar contraseñas que aparezcan en listas de secretos comprometidos (ej: HaveIBeenPwned).
- 🚫 Mostrar la contraseña temporal en la UI después del primer login.
- 🚫 Omitir el registro de auditoría al completar el setup.

## 🎯 MISIÓN
Implementar el flujo que intercepta la navegación de usuarios con `debeCambiarPassword: true`, los redirige a `/setup`, valida la nueva contraseña contra la política NIST 800-63B, actualiza la BD y registra el evento en auditoría.

## 📁 ARCHIVOS ESPERADOS
```text
/src/core/setup
├── api/
│   └── complete/
│       └── route.ts
├── services/
│   └── setup.service.ts
├── middleware/
│   └── setup-guard.ts
└── ui/
    ├── SetupPage.tsx
    └── PasswordStrengthIndicator.tsx
```

## 📋 IMPLEMENTACIÓN DETALLADA (Contratos de ADR-011 / NIST 800-63B)

**`services/setup.service.ts`**:
```typescript
import { prisma } from '@/lib/prisma';
import { hashPassword, verifyPassword } from '@/core/auth/services/password.service';
import { registrarEventoAuditoria } from '@/core/audit/services/audit-logger.service';

// Lista simulada de secretos comprometidos (en producción, usar API de HaveIBeenPwned o similar)
const COMPROMISED_PASSWORDS = new Set([
  'password123', '12345678', 'qwerty123', 'admin1234', 'letmein123'
]);

export class SetupService {
  async completeSetup(
    usuarioId: string,
    nuevaPassword: string,
    ipOrigen: string
  ): Promise<void> {
    // 1. Validar que el usuario existe y requiere cambio
    const usuario = await prisma.usuario.findUnique({
      where: { id: usuarioId },
      select: { debeCambiarPassword: true, passwordHash: true },
    });

    if (!usuario) throw new Error('USUARIO_NO_ENCONTRADO');
    if (!usuario.debeCambiarPassword) {
      throw new Error('SETUP_YA_COMPLETADO');
    }

    // 2. Validar política de contraseña (NIST 800-63B)
    this.validarPoliticaNIST(nuevaPassword);

    // 3. Validar que no sea igual a la contraseña temporal
    const esIgual = await verifyPassword(nuevaPassword, usuario.passwordHash);
    if (esIgual) {
      throw new Error('PASSWORD_NO_PUEDE_SER_IGUAL_A_LA_TEMPORAL');
    }

    // 4. Hashear nueva contraseña con Argon2id
    const nuevoHash = await hashPassword(nuevaPassword);

    // 5. Actualizar usuario (esto invalida todas las sesiones anteriores)
    await prisma.usuario.update({
      where: { id: usuarioId },
      data: {
        passwordHash: nuevoHash,
        debeCambiarPassword: false,
        passwordCambiadaEn: new Date(), // Revocación inmediata de sesiones
      },
    });

    // 6. Registrar en auditoría
    await registrarEventoAuditoria({
      tipo: 'SETUP_COMPLETADO',
      descripcion: 'Usuario completó el setup inicial y cambió su contraseña',
      usuarioId,
      ipOrigen,
    });
  }

  private validarPoliticaNIST(password: string): void {
    const errores: string[] = [];

    // Longitud mínima 8 caracteres (NIST 800-63B §5.1.1.2)
    if (password.length < 8) {
      errores.push('La contraseña debe tener al menos 8 caracteres');
    }

    // Longitud máxima 64 caracteres (prevenir DoS por hash costoso)
    if (password.length > 64) {
      errores.push('La contraseña no puede exceder 64 caracteres');
    }

    // Verificar contra lista de secretos comprometidos
    if (COMPROMISED_PASSWORDS.has(password.toLowerCase())) {
      errores.push('Esta contraseña ha sido comprometida y no puede ser utilizada');
    }

    // No permitir espacios al inicio o final (prevenir errores de copia)
    if (password !== password.trim()) {
      errores.push('La contraseña no puede tener espacios al inicio o final');
    }

    if (errores.length > 0) {
      throw new Error(`POLITICA_NIST_VIOLADA: ${errores.join('; ')}`);
    }
  }
}

export const setupService = new SetupService();
```

**`middleware/setup-guard.ts`**:
```typescript
import { NextRequest, NextResponse } from 'next/server';
import { validateSession } from '@/core/auth/services/session.service';
import { prisma } from '@/lib/prisma';

export async function setupGuard(
  request: NextRequest,
  handler: (req: NextRequest) => Promise<NextResponse>
) {
  const session = await validateSession();
  
  if (!session) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  const usuario = await prisma.usuario.findUnique({
    where: { id: session.usuarioId },
    select: { debeCambiarPassword: true },
  });

  if (!usuario) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  // Si requiere cambio de password y NO está en /setup, redirigir
  if (usuario.debeCambiarPassword && !request.nextUrl.pathname.startsWith('/setup')) {
    return NextResponse.redirect(new URL('/setup', request.url));
  }

  // Si NO requiere cambio y está en /setup, redirigir al dashboard
  if (!usuario.debeCambiarPassword && request.nextUrl.pathname.startsWith('/setup')) {
    return NextResponse.redirect(new URL('/', request.url));
  }

  return handler(request);
}
```

**`ui/PasswordStrengthIndicator.tsx`** (Feedback visual basado en NIST):
```typescript
'use client';

import { useMemo } from 'react';

interface Props {
  password: string;
}

export function PasswordStrengthIndicator({ password }: Props) {
  const feedback = useMemo(() => {
    const checks = [
      { label: 'Mínimo 8 caracteres', passed: password.length >= 8 },
      { label: 'Máximo 64 caracteres', passed: password.length <= 64 && password.length > 0 },
      { label: 'Sin espacios al inicio/final', passed: password === password.trim() },
    ];

    const passedCount = checks.filter(c => c.passed).length;
    const strength = password.length === 0 ? 0 : (passedCount / checks.length) * 100;

    return { checks, strength };
  }, [password]);

  if (password.length === 0) return null;

  return (
    <div className="space-y-2 text-sm">
      <div className="flex items-center gap-2">
        <div className="flex-1 h-2 bg-gray-200 rounded-full overflow-hidden">
          <div
            className={`h-full transition-all ${
              feedback.strength < 50 ? 'bg-red-500' :
              feedback.strength < 100 ? 'bg-yellow-500' : 'bg-green-500'
            }`}
            style={{ width: `${feedback.strength}%` }}
          />
        </div>
      </div>
      <ul className="space-y-1 text-xs text-muted-foreground">
        {feedback.checks.map((check, i) => (
          <li key={i} className={check.passed ? 'text-green-600' : 'text-red-600'}>
            {check.passed ? '✓' : '✗'} {check.label}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ El middleware `setupGuard` redirige a `/setup` si `debeCambiarPassword` es `true` y el usuario intenta acceder a cualquier otra ruta.
2. ✅ `POST /api/setup/complete` valida la contraseña contra la política NIST 800-63B (longitud 8-64, sin espacios, no comprometida).
3. ✅ Al completar el setup, se actualiza `passwordCambiadaEn = now()`, invalidando todas las sesiones anteriores.
4. ✅ Se registra el evento `SETUP_COMPLETADO` en `EventoAuditoria` con el `usuarioId` e `ipOrigen`.
5. ✅ El componente `PasswordStrengthIndicator` muestra feedback visual basado en los criterios NIST (no en composición arbitraria).

## 📚 REFERENCIAS NORMATIVAS
- **ADR-011**: Setup Inicial con Usuario por Defecto.
- **NIST SP 800-63B §5.1.1.2**: Memorized Secrets (política de contraseñas).
- **OWASP ASVS 2.4.3**: Almacenamiento seguro de contraseñas.
- **ESPEC-001**: Modelo `Usuario` (campos `debeCambiarPassword`, `passwordCambiadaEn`).

## 🔧 DEPENDENCIAS TÉCNICAS
```json
{
  "dependencies": {
    "@node-rs/argon2": "1.8.3",
    "@prisma/client": "5.9.1"
  }
}
```
