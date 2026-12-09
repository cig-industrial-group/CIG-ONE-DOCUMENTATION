# 📝 TAREA-012: Pruebas E2E y de Integración del Core

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Stack**: Next.js 16, TypeScript, Vitest (unit/integración), Playwright (E2E), MSW (Mock Service Worker).

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Pirámide de Pruebas**: Unitarias (70%) → Integración (20%) → E2E (10%).
2. **Invariantes de Seguridad**: Toda prueba debe validar un invariante arquitectónico del Core (hash, permisos, grace period, folios).
3. **Reproducibilidad**: Las pruebas deben ejecutarse en cualquier entorno sin dependencias externas reales (usar MSW para mockear bootstrap y licencias).
4. **Aislamiento**: Cada prueba debe usar una base de datos limpia o transacciones que se revierten.

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Escribir pruebas que dependan de servicios externos reales (bootstrap, licencias, GitHub).
- 🚫 Hardcodear credenciales o tokens en archivos de prueba.
- 🚫 Omitir limpieza de base de datos entre pruebas (usar transacciones o reset).
- 🚫 Escribir pruebas que validen implementación en lugar de comportamiento.
- 🚫 Ignorar errores de TypeScript en archivos de prueba (`@ts-ignore` prohibido).
- 🚫 Usar `sleep()` o delays arbitrarios para esperar condiciones (usar `waitFor`).

## 🎯 MISIÓN
Implementar una suite completa de pruebas que validen los invariantes de seguridad y comportamiento crítico del Core, con cobertura mínima del 80% en funciones críticas.

## 📁 ARCHIVOS ESPERADOS
```text
/tests
├── integration/
│   ├── auth/
│   │   ├── password.service.spec.ts
│   │   └── session.service.spec.ts
│   ├── licensing/
│   │   └── license.service.spec.ts
│   ├── database/
│   │   ├── transaccion.service.spec.ts
│   │   └── folio.service.spec.ts
│   └── audit/
│       └── audit-logger.service.spec.ts
├── e2e/
│   ├── setup-flow.spec.ts
│   ├── permission-guard.spec.ts
│   └── license-grace-period.spec.ts
├── fixtures/
│   ├── test-db.ts
│   └── mock-services.ts
└── setup/
    └── global-setup.ts

/vitest.config.ts
/playwright.config.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA (Contratos de ADR-015 / ESPEC-008)

**`vitest.config.ts`**:
```typescript
import { defineConfig } from 'vitest/config';
import path from 'path';

export default defineConfig({
  test: {
    globals: true,
    environment: 'node',
    include: ['tests/integration/**/*.spec.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      thresholds: {
        'src/core/auth/**': 80,
        'src/core/licensing/**': 80,
        'src/core/database/**': 80,
        'src/core/audit/**': 80,
      },
    },
    setupFiles: ['./tests/setup/global-setup.ts'],
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

**`tests/integration/auth/password.service.spec.ts`**:
```typescript
import { describe, it, expect } from 'vitest';
import { hashPassword, verifyPassword } from '@/core/auth/services/password.service';

describe('PasswordService', () => {
  it('debe usar Argon2id con parámetros correctos (ESPEC-001)', async () => {
    const password = 'TestPassword123!';
    const hash = await hashPassword(password);

    // Verificar formato Argon2id
    expect(hash).toMatch(/^\$argon2id\$/);
    
    // Verificar parámetros exactos de ESPEC-001
    expect(hash).toContain('m=65536'); // memoryCost
    expect(hash).toContain('t=3'); // timeCost
    expect(hash).toContain('p=4'); // parallelism
  });

  it('debe generar hashes diferentes para la misma contraseña (salting)', async () => {
    const password = 'TestPassword123!';
    const hash1 = await hashPassword(password);
    const hash2 = await hashPassword(password);

    expect(hash1).not.toBe(hash2);
  });

  it('debe verificar correctamente una contraseña válida', async () => {
    const password = 'TestPassword123!';
    const hash = await hashPassword(password);

    const isValid = await verifyPassword(password, hash);
    expect(isValid).toBe(true);
  });

  it('debe rechazar una contraseña incorrecta', async () => {
    const password = 'TestPassword123!';
    const wrongPassword = 'WrongPassword456!';
    const hash = await hashPassword(password);

    const isValid = await verifyPassword(wrongPassword, hash);
    expect(isValid).toBe(false);
  });
});
```

**`tests/integration/database/folio.service.spec.ts`**:
```typescript
import { describe, it, expect, beforeEach } from 'vitest';
import { folioService } from '@/core/database/services/folio.service';
import { prisma } from '@/lib/prisma';

describe('FolioService', () => {
  beforeEach(async () => {
    await prisma.secuenciaFolio.deleteMany();
  });

  it('debe emitir folios monotónicos únicos (ADR-004)', async () => {
    const clave = 'TEST-20261209';
    await folioService.crearSiNoExiste(clave, 0);

    const folio1 = await folioService.emitirFolio(clave);
    const folio2 = await folioService.emitirFolio(clave);
    const folio3 = await folioService.emitirFolio(clave);

    expect(folio1).toBe('TEST-20261209-0001');
    expect(folio2).toBe('TEST-20261209-0002');
    expect(folio3).toBe('TEST-20261209-0003');
  });

  it('debe manejar concurrencia sin duplicar folios', async () => {
    const clave = 'CONC-20261209';
    await folioService.crearSiNoExiste(clave, 0);

    // Emitir 10 folios concurrentemente
    const promesas = Array.from({ length: 10 }, () => folioService.emitirFolio(clave));
    const folios = await Promise.all(promesas);

    // Verificar que todos son únicos
    const unicos = new Set(folios);
    expect(unicos.size).toBe(10);

    // Verificar que la secuencia es correcta
    const numeros = folios.map(f => parseInt(f.split('-').pop()!)).sort((a, b) => a - b);
    expect(numeros).toEqual([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]);
  });

  it('debe lanzar error si la serie no existe', async () => {
    await expect(folioService.emitirFolio('NONEXISTENT')).rejects.toThrow('SERIE_NO_ENCONTRADA');
  });
});
```

**`tests/integration/licensing/license.service.spec.ts`**:
```typescript
import { describe, it, expect, beforeEach, vi } from 'vitest';
import { licenseService } from '@/core/licensing/services/license.service';
import { prisma } from '@/lib/prisma';

describe('LicenseService', () => {
  beforeEach(async () => {
    await prisma.licencia.deleteMany();
    vi.restoreAllMocks();
  });

  it('debe operar en grace period si ultimaValidacionExitosa < 72h (ADR-002)', async () => {
    // Crear licencia con última validación exitosa hace 24 horas
    const hace24h = new Date(Date.now() - 24 * 60 * 60 * 1000);
    await prisma.licencia.create({
      data: {
        clave: 'TEST-LICENSE',
        empresa: 'Test Corp',
        tipo: 'SUSCRIPCION',
        modulos: JSON.stringify(['manufacturing']),
        fechaInicio: new Date(),
        fingerprint: 'test-fingerprint',
        activa: true,
        ultimaValidacionExitosa: hace24h,
        intentosFallidos: 0,
      },
    });

    // Mockear fetch para simular fallo de red
    vi.spyOn(global, 'fetch').mockRejectedValue(new Error('Network error'));

    const resultado = await licenseService.validateAndCheck();

    expect(resultado.isValid).toBe(true);
    expect(resultado.reason).toBe('GRACE_PERIOD');
  });

  it('debe bloquear si grace period expiró (>72h)', async () => {
    // Crear licencia con última validación exitosa hace 73 horas
    const hace73h = new Date(Date.now() - 73 * 60 * 60 * 1000);
    await prisma.licencia.create({
      data: {
        clave: 'TEST-LICENSE',
        empresa: 'Test Corp',
        tipo: 'SUSCRIPCION',
        modulos: JSON.stringify(['manufacturing']),
        fechaInicio: new Date(),
        fingerprint: 'test-fingerprint',
        activa: true,
        ultimaValidacionExitosa: hace73h,
        intentosFallidos: 0,
      },
    });

    vi.spyOn(global, 'fetch').mockRejectedValue(new Error('Network error'));

    const resultado = await licenseService.validateAndCheck();

    expect(resultado.isValid).toBe(false);
    expect(resultado.reason).toBe('EXPIRED_OR_INVALID');
  });
});
```

**`tests/e2e/setup-flow.spec.ts`** (Playwright):
```typescript
import { test, expect } from '@playwright/test';
import { prisma } from '@/lib/prisma';
import { hash } from '@node-rs/argon2';

test.describe('Setup Flow', () => {
  test('debe forzar cambio de contraseña en primer login', async ({ page }) => {
    // Crear usuario con debeCambiarPassword = true
    const passwordHash = await hash('TempPassword123!', {
      timeCost: 3, memoryCost: 65536, parallelism: 4, hashLength: 32,
    });

    const rol = await prisma.rol.findUnique({ where: { clave: 'ADMIN_SISTEMA' } });
    await prisma.usuario.create({
      data: {
        nombre: 'Test User',
        correo: 'test-setup@cig-one.local',
        passwordHash,
        rolId: rol!.id,
        debeCambiarPassword: true,
      },
    });

    // Login
    await page.goto('/login');
    await page.fill('[data-testid="email"]', 'test-setup@cig-one.local');
    await page.fill('[data-testid="password"]', 'TempPassword123!');
    await page.click('[data-testid="login-button"]');

    // Debe redirigir a /setup
    await expect(page).toHaveURL('/setup');

    // Intentar navegar a otra ruta debe redirigir de vuelta a /setup
    await page.goto('/dashboard');
    await expect(page).toHaveURL('/setup');
  });

  test('debe validar política NIST 800-63B', async ({ page }) => {
    // ... (similar al test anterior, pero probando validaciones de contraseña)
    // Contraseña muy corta (<8 chars) debe ser rechazada
    // Contraseña comprometida debe ser rechazada
  });
});
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ **Prueba de Invariante Criptográfico**: Verifica que `passwordHash` contiene `$argon2id$`, `m=65536`, `t=3`, `p=4`.
2. ✅ **Prueba de Folios Monotónicos**: Dos llamadas concurrentes a `emitirFolio()` retornan folios diferentes (sin condición de carrera).
3. ✅ **Prueba de Grace Period**: Simula una licencia con `ultimaValidacionExitosa` hace 73 horas y verifica que `validateAndCheck()` retorna `{ isValid: false }`.
4. ✅ **Prueba de Setup Flow**: Un usuario con `debeCambiarPassword: true` es redirigido a `/setup` y no puede navegar a otras rutas.
5. ✅ `bun run test` ejecuta Vitest con cobertura >80% en `src/core/auth`, `licensing`, `database`, y `audit`.
6. ✅ `bun run test:e2e` ejecuta Playwright sin errores.

## 📚 REFERENCIAS NORMATIVAS
- **ADR-015**: Estrategia de Pruebas.
- **ESPEC-008**: Estándares de Código.
- **ISO/IEC 27001 A.8.29**: Pruebas de Seguridad en el Desarrollo.

## 🔧 DEPENDENCIAS TÉCNICAS
```json
{
  "devDependencies": {
    "vitest": "1.2.0",
    "@vitest/coverage-v8": "1.2.0",
    "@playwright/test": "1.41.0",
    "msw": "2.1.0"
  }
}
```
