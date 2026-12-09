# 📝 TAREA-002: Esquema de Prisma + Migración + Seed Seguro

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Visión**: Ecosistema empresarial modular para manufactura industrial.
- **Stack**: Prisma (Latest), PostgreSQL 16+, Bun.

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Integridad impuesta por el motor**: PostgreSQL valida tipos y restricciones.
2. **Referencias Suaves + Snapshots**: Las tablas transaccionales/auditoría NO usan FK hacia entidades de negocio (ADR-008). Solo `Usuario` y `Rol` (entidades de Core) pueden tener FK entre sí.
3. **Integridad Numérica Exacta**: Usar `Decimal` en Prisma (mapeado a `NUMERIC` en Postgres) para cualquier valor monetario o de cantidad (ADR-006).

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Crear Foreign Keys (`@relation`) hacia entidades que no sean `Rol` o `Usuario` dentro del Core.
- 🚫 Usar `Float` o `Double` en cualquier campo.
- 🚫 Hardcodear la contraseña del usuario admin en el seed.
- 🚫 Permitir que el seed se ejecute en producción sin salvaguardas.

## 🎯 MISIÓN
Implementar el esquema de Prisma **exactamente** como se define en ESPEC-001, incluyendo los modelos `Rol`, `Usuario`, `Licencia`, `ModuloInstalado`, `Configuracion`, `EventoAuditoria`, `SecuenciaFolio` y `Papelera`. Crear un seed seguro que genere el rol `ADMIN_SISTEMA` y un usuario con contraseña aleatoria criptográfica.

## 📁 ARCHIVOS ESPERADOS
```text
/prisma
├── schema.prisma
├── migrations/
│   └── 0001_init/
│       └── migration.sql
└── seed.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA (Contrato de ESPEC-001)
```prisma
// Extracto crítico de ESPEC-001
model Rol {
  id          String    @id @default(cuid())
  clave       String    @unique // ej: "ADMIN_SISTEMA"
  nombre      String
  nombreEn    String
  descripcion String?
  permisos    String    // JSON stringificado: ["core.usuarios.ver", ...]
  sistema     Boolean   @default(false)
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
  usuarios    Usuario[]
}

model Usuario {
  id                    String    @id @default(cuid())
  nombre                String
  correo                String    @unique
  passwordHash          String    // Formato: $argon2id$v=19$m=65536,t=3,p=4$...
  rolId                 String
  activo                Boolean   @default(true)
  debeCambiarPassword   Boolean   @default(false)
  passwordCambiadaEn    DateTime  @default(now()) // Para revocación de sesiones (OWASP 3.3.1)
  ultimoAcceso          DateTime?
  createdAt             DateTime  @default(now())
  updatedAt             DateTime  @updatedAt
  rol                   Rol       @relation(fields: [rolId], references: [id])
}

model EventoAuditoria {
  id            String   @id @default(cuid())
  tipo          String   // ej: "LOGIN_EXITOSO"
  descripcion   String
  datos         String?  // JSON stringificado
  usuarioId     String?  // Referencia suave (sin @relation)
  usuarioNombre String?  // Snapshot
  ipOrigen      String?
  createdAt     DateTime @default(now())
}

model SecuenciaFolio {
  id            String   @id @default(cuid())
  clave         String   @unique // ej: "SAL-20261204"
  ultimo        Int
  actualizadoEn DateTime @updatedAt
}
// (Incluir también: Licencia, ModuloInstalado, Configuracion, Papelera según ESPEC-001)
```

**`seed.ts`** (Lógica de contraseña segura):
```typescript
import { PrismaClient } from '@prisma/client';
import { hash } from '@node-rs/argon2';
import { randomBytes } from 'crypto';

const prisma = new PrismaClient();

async function main() {
  // 1. Crear Rol ADMIN_SISTEMA
  await prisma.rol.upsert({
    where: { clave: 'ADMIN_SISTEMA' },
    update: {},
    create: {
      clave: 'ADMIN_SISTEMA',
      nombre: 'Administrador del Sistema',
      nombreEn: 'System Administrator',
      permisos: JSON.stringify(['TODOS']), // Lógica especial para ADMIN_SISTEMA
      sistema: true,
    },
  });

  // 2. Generar contraseña aleatoria criptográficamente segura
  const tempPassword = randomBytes(16).toString('base64');
  const passwordHash = await hash(tempPassword, {
    timeCost: 3,
    memoryCost: 65536,
    parallelism: 4,
    hashLength: 32,
  });

  // 3. Crear usuario admin
  const admin = await prisma.usuario.upsert({
    where: { correo: 'admin@cig-one.local' },
    update: {},
    create: {
      nombre: 'Administrador Inicial',
      correo: 'admin@cig-one.local',
      passwordHash,
      rolId: (await prisma.rol.findUnique({ where: { clave: 'ADMIN_SISTEMA' } }))!.id,
      debeCambiarPassword: true,
    },
  });

  console.log('✅ Seed completado.');
  console.log('⚠️  CREDENCIALES INICIALES (Cambiar en el primer login):');
  console.log(`   Correo: admin@cig-one.local`);
  console.log(`   Contraseña: ${tempPassword}`);
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ `bunx prisma generate` y `bunx prisma migrate dev --name init` ejecutan sin errores.
2. ✅ El campo `permisos` en `Rol` es de tipo `String` (para almacenar JSON stringificado, como exige ESPEC-001).
3. ✅ No existen `@relation` en `EventoAuditoria` o `Papelera` hacia `Usuario` (solo campos `String` para referencia suave).
4. ✅ Al ejecutar `bunx prisma db seed`, se imprime la contraseña aleatoria en consola y el usuario tiene `debeCambiarPassword: true`.

## 📚 REFERENCIAS NORMATIVAS
- **ESPEC-001**: Esquema de Base de Datos del Core.
- **ADR-006**: Integridad Numérica Exacta.
- **ADR-008**: Referencias Suaves + Snapshots.
- **NIST SP 800-63B §5.1.1.2**: Generación criptográfica de secretos.

## 🔧 DEPENDENCIAS TÉCNICAS
```json
{
  "dependencies": {
    "@prisma/client": "5.9.1",
    "@node-rs/argon2": "1.8.3"
  },
  "devDependencies": {
    "prisma": "5.9.1"
  }
}
```
