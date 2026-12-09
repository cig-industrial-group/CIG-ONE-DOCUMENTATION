# 📝 TAREA-009: Flujo de Setup Inicial Seguro

## 🎯 CONTEXTO DEL PROYECTO

**Nombre**: CIG ONE  
**Visión**: Ecosistema empresarial modular para manufactura industrial con arquitectura Core + Módulos Descargables  
**Modelo**: Licenciamiento por módulos (perpetuo/suscripción) con validación online + grace period 72h  
**Arquitectura**: Core (cascarón base) + Módulos independientes descargables desde GitHub Releases  
**Stack Tecnológico**:
- Framework: Next.js 16 (App Router)
- UI: React 19
- Lenguaje: TypeScript (modo estricto)
- ORM: Prisma (latest)
- Base de Datos: PostgreSQL 16+
- Hash de Contraseñas: @node-rs/argon2 (latest)
- Runtime: Bun (latest)

## 🛡️ PRINCIPIOS FUNDAMENTALES

1. **Fail-Fast**: Si el usuario admin no cambia la contraseña inicial, el sistema NO permite continuar
2. **Defensa en Profundidad**: Validación de complejidad de contraseña en backend + frontend
3. **Trazabilidad Absoluta**: El cambio de contraseña inicial se registra en auditoría
4. **Secure UX**: El flujo es intuitivo pero no compromete la seguridad

## 🚫 PROHIBICIONES ABSOLUTAS

- Permitir que el usuario omita el cambio de contraseña inicial
- Aceptar contraseñas débiles (menos de 12 caracteres, sin complejidad)
- Hardcodear la contraseña inicial en código o documentación
- Mostrar la contraseña inicial en la UI después del primer login
- Permitir que el usuario reuse la contraseña inicial
- Omitir registro de auditoría en el cambio de contraseña

## 🎯 MISIÓN

Crear el flujo de setup inicial que fuerza al administrador a cambiar su contraseña aleatoria generada criptográficamente durante el seed. El sistema debe interceptar cualquier navegación si `requiresPasswordChange: true` y redirigir al flujo de cambio de contraseña.

## 📁 ARCHIVOS ESPERADOS

```
/src/core/setup
├── api/
│   └── complete-setup/
│       └── route.ts
├── services/
│   └── setup.service.ts
├── components/
│   ├── ForcePasswordChange.tsx
│   └── PasswordStrengthIndicator.tsx
└── middleware/
    └── setup-guard.ts

/src/app
└── setup/
    └── page.tsx
```

## 📋 IMPLEMENTACIÓN DETALLADA

### setup.service.ts

```typescript
import { prisma } from '@/lib/prisma';
import { hashPassword, verifyPassword } from '@/core/auth/services/password.service';
import { registrarEventoAuditoria } from '@/core/audit/services/audit-logger.service';

export class SetupService {
  async completeSetup(
    userId: string,
    newPassword: string,
    ipAddress: string
  ): Promise<void> {
    // 1. Validar que el usuario requiere cambio de contraseña
    const user = await prisma.user.findUnique({
      where: { id: userId },
    });

    if (!user) {
      throw new Error('Usuario no encontrado');
    }

    if (!user.requiresPasswordChange) {
      throw new Error('El usuario ya completó el setup inicial');
    }

    // 2. Validar que la nueva contraseña no sea igual a la anterior
    const isSamePassword = await verifyPassword(newPassword, user.passwordHash);
    if (isSamePassword) {
      throw new Error('La nueva contraseña no puede ser igual a la contraseña inicial');
    }

    // 3. Validar complejidad de contraseña
    this.validatePasswordComplexity(newPassword);

    // 4. Hashear nueva contraseña
    const newPasswordHash = await hashPassword(newPassword);

    // 5. Actualizar usuario
    await prisma.user.update({
      where: { id: userId },
      data: {
        passwordHash: newPasswordHash,
        requiresPasswordChange: false,
      },
    });

    // 6. Registrar en auditoría
    await registrarEventoAuditoria({
      userId,
      action: 'SETUP_COMPLETED',
      resource: 'user',
      metadata: { userId },
      ipAddress,
    });
  }

  private validatePasswordComplexity(password: string): void {
    const errors: string[] = [];

    if (password.length < 12) {
      errors.push('La contraseña debe tener al menos 12 caracteres');
    }

    if (!/[A-Z]/.test(password)) {
      errors.push('La contraseña debe contener al menos una letra mayúscula');
    }

    if (!/[a-z]/.test(password)) {
      errors.push('La contraseña debe contener al menos una letra minúscula');
    }

    if (!/[0-9]/.test(password)) {
      errors.push('La contraseña debe contener al menos un número');
    }

    if (!/[!@#$%^&*()_+\-=\[\]{};':"\\|,.<>\/?]/.test(password)) {
      errors.push('La contraseña debe contener al menos un carácter especial');
    }

    if (errors.length > 0) {
      throw new Error(errors.join('. '));
    }
  }
}
```

### setup-guard.ts (Middleware)

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { validateSession } from '@/core/auth/services/session.service';

export async function setupGuard(
  request: NextRequest,
  handler: (req: NextRequest) => Promise<NextResponse>
) {
  const token = request.cookies.get('session_token')?.value;

  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  const user = await validateSession(token);

  if (!user) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  // Si el usuario requiere cambio de contraseña, redirigir a /setup
  if (user.requiresPasswordChange && request.nextUrl.pathname !== '/setup') {
    return NextResponse.redirect(new URL('/setup', request.url));
  }

  // Si el usuario NO requiere cambio de contraseña, no permitir acceso a /setup
  if (!user.requiresPasswordChange && request.nextUrl.pathname === '/setup') {
    return NextResponse.redirect(new URL('/', request.url));
  }

  return handler(request);
}
```

### PasswordStrengthIndicator.tsx

```typescript
'use client';

import { useMemo } from 'react';
import { Check, X } from 'lucide-react';

interface PasswordStrengthIndicatorProps {
  password: string;
}

export function PasswordStrengthIndicator({ password }: PasswordStrengthIndicatorProps) {
  const requirements = useMemo(() => {
    return [
      { label: 'Al menos 12 caracteres', met: password.length >= 12 },
      { label: 'Una letra mayúscula', met: /[A-Z]/.test(password) },
      { label: 'Una letra minúscula', met: /[a-z]/.test(password) },
      { label: 'Un número', met: /[0-9]/.test(password) },
      {
        label: 'Un carácter especial',
        met: /[!@#$%^&*()_+\-=\[\]{};':"\\|,.<>\/?]/.test(password),
      },
    ];
  }, [password]);

  const strength = useMemo(() => {
    const metCount = requirements.filter((r) => r.met).length;
    if (metCount === 0) return { label: 'Muy débil', color: 'text-red-500', width: '0%' };
    if (metCount <= 2) return { label: 'Débil', color: 'text-red-500', width: '25%' };
    if (metCount <= 3) return { label: 'Regular', color: 'text-yellow-500', width: '50%' };
    if (metCount <= 4) return { label: 'Fuerte', color: 'text-blue-500', width: '75%' };
    return { label: 'Muy fuerte', color: 'text-green-500', width: '100%' };
  }, [requirements]);

  return (
    <div className="space-y-2">
      <div className="flex justify-between text-sm">
        <span className="text-muted-foreground">Fortaleza de la contraseña:</span>
        <span className={strength.color}>{strength.label}</span>
      </div>
      <div className="h-2 bg-muted rounded-full overflow-hidden">
        <div
          className={`h-full ${strength.color.replace('text-', 'bg-')} transition-all`}
          style={{ width: strength.width }}
        />
      </div>
      <ul className="space-y-1 text-sm">
        {requirements.map((req, index) => (
          <li key={index} className="flex items-center gap-2">
            {req.met ? (
              <Check className="h-4 w-4 text-green-500" />
            ) : (
              <X className="h-4 w-4 text-red-500" />
            )}
            <span className={req.met ? 'text-green-500' : 'text-muted-foreground'}>
              {req.label}
            </span>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### ForcePasswordChange.tsx

```typescript
'use client';

import { useState } from 'react';
import { useRouter } from 'next/navigation';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { Alert, AlertDescription } from '@/components/ui/alert';
import { AlertCircle, Loader2 } from 'lucide-react';
import { PasswordStrengthIndicator } from './PasswordStrengthIndicator';

export function ForcePasswordChange() {
  const router = useRouter();
  const [newPassword, setNewPassword] = useState('');
  const [confirmPassword, setConfirmPassword] = useState('');
  const [error, setError] = useState('');
  const [isLoading, setIsLoading] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setError('');

    if (newPassword !== confirmPassword) {
      setError('Las contraseñas no coinciden');
      return;
    }

    setIsLoading(true);

    try {
      const response = await fetch('/api/setup/complete-setup', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ newPassword }),
      });

      if (!response.ok) {
        const data = await response.json();
        throw new Error(data.error || 'Error al completar el setup');
      }

      router.push('/');
      router.refresh();
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Error desconocido');
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-background">
      <div className="w-full max-w-md space-y-6 p-8">
        <div className="space-y-2 text-center">
          <h1 className="text-3xl font-bold">Configuración Inicial</h1>
          <p className="text-muted-foreground">
            Por seguridad, debe cambiar su contraseña antes de continuar
          </p>
        </div>

        <form onSubmit={handleSubmit} className="space-y-4">
          <div className="space-y-2">
            <Label htmlFor="newPassword">Nueva Contraseña</Label>
            <Input
              id="newPassword"
              type="password"
              value={newPassword}
              onChange={(e) => setNewPassword(e.target.value)}
              required
              disabled={isLoading}
            />
          </div>

          <PasswordStrengthIndicator password={newPassword} />

          <div className="space-y-2">
            <Label htmlFor="confirmPassword">Confirmar Contraseña</Label>
            <Input
              id="confirmPassword"
              type="password"
              value={confirmPassword}
              onChange={(e) => setConfirmPassword(e.target.value)}
              required
              disabled={isLoading}
            />
          </div>

          {error && (
            <Alert variant="destructive">
              <AlertCircle className="h-4 w-4" />
              <AlertDescription>{error}</AlertDescription>
            </Alert>
          )}

          <Button type="submit" className="w-full" disabled={isLoading}>
            {isLoading && <Loader2 className="mr-2 h-4 w-4 animate-spin" />}
            Completar Configuración
          </Button>
        </form>
      </div>
    </div>
  );
}
```

### route.ts (API Endpoint)

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { validateSession } from '@/core/auth/services/session.service';
import { SetupService } from '../services/setup.service';

const setupService = new SetupService();

export async function POST(request: NextRequest) {
  try {
    // 1. Validar sesión
    const token = request.cookies.get('session_token')?.value;
    if (!token) {
      return NextResponse.json({ error: 'No autenticado' }, { status: 401 });
    }

    const user = await validateSession(token);
    if (!user) {
      return NextResponse.json({ error: 'Sesión inválida' }, { status: 401 });
    }

    // 2. Validar que el usuario requiere cambio de contraseña
    if (!user.requiresPasswordChange) {
      return NextResponse.json(
        { error: 'El usuario ya completó el setup inicial' },
        { status: 400 }
      );
    }

    // 3. Validar cuerpo de la request
    const body = await request.json();
    const { newPassword } = body;

    if (!newPassword || typeof newPassword !== 'string') {
      return NextResponse.json(
        { error: 'Contraseña no proporcionada' },
        { status: 400 }
      );
    }

    // 4. Completar setup
    const ipAddress = request.headers.get('x-forwarded-for') || 'unknown';
    await setupService.completeSetup(user.id, newPassword, ipAddress);

    return NextResponse.json({ success: true });
  } catch (error) {
    const message = error instanceof Error ? error.message : 'Error desconocido';
    return NextResponse.json({ error: message }, { status: 400 });
  }
}
```

### page.tsx (Setup Page)

```typescript
import { ForcePasswordChange } from '@/core/setup/components/ForcePasswordChange';

export default function SetupPage() {
  return <ForcePasswordChange />;
}
```

## ✅ CRITERIOS DE ACEPTACIÓN

1. ✅ Al detectar `requiresPasswordChange: true`, el sistema redirige a `/setup`
2. ✅ El usuario no puede navegar a otras páginas hasta completar el setup
3. ✅ La nueva contraseña debe cumplir con políticas de complejidad (12+ caracteres, mayúsculas, minúsculas, números, especiales)
4. ✅ La nueva contraseña no puede ser igual a la contraseña inicial
5. ✅ Una vez cambiada, se actualiza `requiresPasswordChange` a `false`
6. ✅ El evento se registra en el ledger de auditoría con acción `SETUP_COMPLETED`
7. ✅ Indicador visual de fortaleza de contraseña en tiempo real
8. ✅ Validación en frontend y backend (defensa en profundidad)
9. ✅ TypeScript estricto: todos los tipos definidos
10. ✅ UI responsiva y accesible con shadcn/ui

## 📚 REFERENCIAS NORMATIVAS

- **ADR-011**: Setup Inicial con Usuario por Defecto
- **NIST SP 800-63B §5.1.1.2**: Memorized Secrets (complejidad de contraseñas)
- **OWASP ASVS 2.4.3**: Políticas de contraseñas
- **ISO/IEC 27001:2022 A.8.25**: Desarrollo Seguro

## 🔧 DEPENDENCIAS TÉCNICAS

```json
{
  "dependencies": {
    "@prisma/client": "^5.8.0",
    "@node-rs/argon2": "^1.8.0"
  }
}
```
