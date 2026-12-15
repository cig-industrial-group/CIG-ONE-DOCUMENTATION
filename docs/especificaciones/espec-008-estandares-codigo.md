# ESPEC-008: Estándares de Código

## Propósito

Definir los estándares de código obligatorios para todos los desarrolladores y agentes de IA que trabajen en CIG ONE. Estos estándares garantizan:

- Consistencia en el código.
- Legibilidad y mantenibilidad.
- Seguridad y cumplimiento normativo.
- Facilidad de auditoría.
- Prevención de anti-patrones comunes.

## Alcance

Aplica a:

- Core de CIG ONE.
- Todos los módulos oficiales (Manufacturing, IQC, Supply, etc.).
- Scripts de migración, seed y utilidades.
- Pruebas unitarias y E2E.

---

## 1. Principios SOLID (Obligatorios)

### 1.1 SRP — Single Responsibility Principle

**Regla**: Cada archivo, módulo o función tiene una única responsabilidad.

**Ejemplo correcto**:

```typescript
// ✅ CORRECTO: Cada archivo tiene una responsabilidad
// src/modulos/usuarios/servicios/nucleo.ts
export function aUsuario(u: FilaUsuario) {
  /* proyección */
}

// src/modulos/usuarios/servicios/validaciones.ts
export function validarCorreo(correo: string) {
  /* validación */
}

// src/modulos/usuarios/servicios/auditoria.ts
export function registrarCreacionUsuario(usuario: Usuario) {
  /* auditoría */
}
```

**Ejemplo incorrecto**:

```typescript
// ❌ INCORRECTO: Un solo archivo hace todo
// src/modulos/usuarios/servicios/todo.ts
export function crearUsuario(datos: any) {
  // valida + persiste + audita + envía email + proyecta
}
```

### 1.2 OCP — Open/Closed Principle

**Regla**: Las entidades están abiertas para extensión pero cerradas para modificación.

**Implementación**: Uso de estrategias, decoradores y registros de módulos.

**Ejemplo**:

```typescript
// ✅ CORRECTO: Extensible sin modificar código existente
// src/lib/validadores.ts
export interface Validador<T> {
  validar(valor: T): ResultadoValidacion;
}

// Nuevo validador se agrega sin modificar los existentes
export class ValidadorCorreo implements Validador<string> {
  validar(correo: string): ResultadoValidacion {
    /* ... */
  }
}
```

### 1.3 LSP — Liskov Substitution Principle

**Regla**: Los subtipos deben ser sustituibles por sus tipos base sin alterar el comportamiento.

**Implementación**: Interfaces bien definidas, contratos claros.

### 1.4 ISP — Interface Segregation Principle

**Regla**: Múltiples interfaces específicas son mejores que una interfaz general.

**Ejemplo**:

```typescript
// ✅ CORRECTO: Interfaces segregadas
interface Lector<T> {
  leer(id: string): Promise<T>;
}
interface Escritor<T> {
  escribir(entidad: T): Promise<T>;
}
interface Eliminador {
  eliminar(id: string): Promise<void>;
}

// ❌ INCORRECTO: Interfaz monolítica
interface Repositorio<T> {
  leer(id: string): Promise<T>;
  escribir(entidad: T): Promise<T>;
  eliminar(id: string): Promise<void>;
  listar(): Promise<T[]>;
  buscar(filtros: any): Promise<T[]>;
  // ... 20 métodos más
}
```

### 1.5 DIP — Dependency Inversion Principle

**Regla**: Depender de abstracciones, no de implementaciones.

**Implementación**: Inyección de dependencias mediante parámetros de función.

**Ejemplo**:

```typescript
// ✅ CORRECTO: Dependencia de abstracción
export async function crearUsuario(
  datos: DatosUsuario,
  deps: {
    db: PrismaClient;
    hashPassword: (password: string) => Promise<string>;
    registrarAuditoria: (evento: EventoAuditoria) => Promise<void>;
  },
) {
  const passwordHash = await deps.hashPassword(datos.password);
  // ...
}

// En producción:
await crearUsuario(datos, { db, hashPassword: argon2id, registrarAuditoria: registrar });

// En pruebas:
await crearUsuario(datos, { db: dbMock, hashPassword: mockHash, registrarAuditoria: mockAudit });
```

---

## 2. Convenciones de Nomenclatura

### 2.1 Archivos y Carpetas

| Elemento            | Convención                  | Ejemplo                            |
| ------------------- | --------------------------- | ---------------------------------- |
| Carpetas de módulos | minúsculas, plural          | `src/modulos/usuarios/`            |
| Archivos de lógica  | camelCase                   | `nucleo.ts`, `validaciones.ts`     |
| Componentes React   | PascalCase                  | `GestionUsuarios.tsx`              |
| Hooks               | camelCase con prefijo `use` | `useIdioma.ts`, `useToast.ts`      |
| Utilidades          | camelCase                   | `numerico.ts`, `reintentos.ts`     |
| Pruebas             | mismo nombre + `.test.ts`   | `numerico.test.ts`                 |
| Scripts             | kebab-case                  | `permisos-core-v1.ts`              |
| ADRs                | kebab-case con número       | `001-arquitectura-core-modulos.md` |

### 2.2 Variables y Funciones

| Elemento            | Convención                       | Ejemplo                                    |
| ------------------- | -------------------------------- | ------------------------------------------ |
| Variables locales   | camelCase                        | `usuarioActual`, `contadorIntentos`        |
| Constantes          | UPPER_SNAKE_CASE                 | `GRACE_PERIOD_HORAS`, `MAX_INTENTOS_LOGIN` |
| Funciones           | camelCase, verbo al inicio       | `validarCorreo()`, `crearUsuario()`        |
| Funciones booleanas | prefijo `es`, `tiene`, `puede`   | `esAdmin()`, `tienePermiso()`              |
| Tipos e Interfaces  | PascalCase                       | `Usuario`, `DatosCreacionUsuario`          |
| Enums               | PascalCase (valores UPPER_SNAKE) | `TipoLicencia.DEMO`                        |
| Claves de permisos  | dot.case                         | `core.usuarios.ver`                        |
| Claves de auditoría | UPPER_SNAKE_CASE                 | `LOGIN_EXITOSO`, `MODULO_DESCARGADO`       |
| Claves i18n         | dot.case                         | `comun.guardar`, `usuarios.titulo`         |

### 2.3 Modelos de Base de Datos

| Elemento        | Convención               | Ejemplo                              |
| --------------- | ------------------------ | ------------------------------------ |
| Modelos Prisma  | PascalCase, singular     | `Usuario`, `Licencia`                |
| Campos          | camelCase                | `passwordHash`, `fechaExpiracion`    |
| IDs             | `id` (String, cuid)      | `id String @id @default(cuid())`     |
| Timestamps      | `createdAt`, `updatedAt` | `createdAt DateTime @default(now())` |
| Flags booleanos | prefijo afirmativo       | `activo`, `firmaValida`              |

### 2.4 Endpoints API

| Elemento             | Convención         | Ejemplo                         |
| -------------------- | ------------------ | ------------------------------- |
| Rutas                | minúsculas, plural | `/api/usuarios`, `/api/modulos` |
| Parámetros dinámicos | `[id]`             | `/api/usuarios/[id]/route.ts`   |
| Query params         | camelCase          | `?incluirInactivos=true`        |

### 2.5 Nombres en Español

**Regla**: Todo el código (variables, funciones, tipos, comentarios) se escribe en **español**, excepto:

- Palabras reservadas del lenguaje (`if`, `for`, `return`, etc.).
- Nombres de librerías externas (`Prisma`, `NextResponse`, etc.).
- Términos técnicos universalmente aceptados en inglés (`hash`, `token`, `middleware`, `endpoint`).

**Justificación**: El equipo base es hispanohablante. Código en español mejora la mantenibilidad y reduce la barrera de entrada.

---

## 3. Estructura de Archivos y Carpetas

### 3.1 Estructura del Core

```
cig-one/
├── docs/
│   ├── adr/                          # Decisiones Arquitectónicas
│   └── especificaciones/             # Especificaciones técnicas
├── prisma/
│   ├── schema.prisma                 # Esquema de BD
│   ├── migrations/                   # Migraciones versionadas
│   └── seed.ts                       # Seed inicial
├── src/
│   ├── app/
│   │   ├── api/                      # Rutas API (solo guardias + delegación)
│   │   │   ├── auth/
│   │   │   ├── usuarios/
│   │   │   ├── licencias/
│   │   │   ├── modulos/
│   │   │   ├── configuracion/
│   │   │   └── auditoria/
│   │   ├── (auth)/                   # Rutas de autenticación (UI)
│   │   ├── (activacion)/             # Flujo de activación
│   │   ├── (dashboard)/              # Dashboard principal
│   │   ├── layout.tsx                # Layout raíz
│   │   └── page.tsx                  # Página de inicio
│   ├── modulos/
│   │   ├── nucleo/                   # Core kernel
│   │   │   ├── autenticacion/
│   │   │   ├── usuarios/
│   │   │   ├── licencias/
│   │   │   ├── modulos/
│   │   │   ├── configuracion/
│   │   │   └── auditoria/
│   │   └── compartidos/              # UI y utilidades compartidas
│   │       ├── ui/                   # Componentes shadcn/ui
│   │       ├── idioma/               # i18n
│   │       └── tipos/                # Tipos compartidos
│   ├── components/                   # Componentes globales
│   ├── hooks/                        # Hooks globales
│   ├── lib/                          # Utilidades transversales
│   │   ├── db.ts
│   │   ├── licencias.ts
│   │   ├── bootstrap.ts
│   │   ├── descargador.ts
│   │   ├── numerico.ts
│   │   ├── reintentos.ts
│   │   ├── fingerprint.ts
│   │   └── version.ts
│   ├── middleware.ts                 # Middleware global (auth, licencia)
│   └── instrumentation.ts            # Arranque del sistema (Fail-Fast)
├── modulos-activos/                  # Módulos descargados instalados
├── scripts/                          # Scripts de migración, pruebas
├── infra/                            # Configuración de infraestructura
└── public/                           # Assets estáticos
```

### 3.2 Estructura de un Módulo (ej: Manufacturing)

```
cig-modulo-manufacturing/
├── manifiesto.json                   # Metadatos del módulo (firmado)
├── package.json                      # Dependencias del módulo
├── prisma/
│   └── schema.prisma                 # Extensiones al esquema del Core
├── src/
│   ├── app/
│   │   └── (manufacturing)/          # Rutas del módulo
│   ├── modulos/
│   │   └── manufacturing/
│   │       ├── componentes/          # Componentes UI específicos
│   │       ├── servicios/
│   │       │   ├── nucleo.ts         # Lógica de negocio
│   │       │   ├── api.ts            # Cliente HTTP
│   │       │   ├── consultas.ts      # React Query hooks
│   │       │   └── validaciones.ts   # Validaciones de dominio
│   │       ├── tipos.ts              # Tipos del módulo
│   │       └── index.tsx             # Punto de entrada
│   └── lib/                          # Utilidades específicas del módulo
└── scripts/
    └── test-manufacturing.py         # Pruebas E2E
```

### 3.3 Estructura Interna de un Servicio

```
src/modulos/<modulo>/servicios/
├── nucleo.ts          # Lógica de negocio pura (proyecciones, transformaciones)
├── api.ts             # Cliente HTTP (fetch + traducción de errores)
├── consultas.ts       # React Query hooks (useQuery, useMutation)
├── validaciones.ts    # Validaciones de dominio (schemas, predicates)
└── auditoria.ts       # Registro de eventos de auditoría
```

---

## 4. TypeScript (Tipado Estricto)

### 4.1 Configuración de `tsconfig.json`

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "alwaysStrict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "exactOptionalPropertyTypes": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

### 4.2 Prohibiciones de Tipado

| Prohibición                         | Razón                               | Alternativa                 |
| ----------------------------------- | ----------------------------------- | --------------------------- |
| `any`                               | Elimina todas las garantías de tipo | Tipo específico o `unknown` |
| `@ts-ignore`                        | Oculta errores de tipo              | Corregir el error           |
| `@ts-nocheck`                       | Deshabilita verificación en archivo | Corregir los errores        |
| `as any`                            | Fuerza tipado inseguro              | Type guard o validación     |
| Non-null assertion (`!`)            | Asume que un valor no es null       | Validación explícita        |
| Type assertion insegura (`as Tipo`) | Puede ocultar errores               | Type guard o validación     |

### 4.3 Patrones de Tipado Recomendados

#### Type Guards

```typescript
// ✅ CORRECTO: Type guard explícito
function esUsuario(valor: unknown): valor is Usuario {
  return typeof valor === 'object' && valor !== null && 'id' in valor && 'correo' in valor;
}

// Uso
if (esUsuario(datos)) {
  // TypeScript sabe que datos es Usuario
}
```

#### Tipos Discriminados

```typescript
// ✅ CORRECTO: Tipos discriminados para estados
type Resultado<T> = { exito: true; datos: T } | { exito: false; error: CodigoError };

function procesar(): Resultado<Usuario> {
  // ...
}
```

#### Const Assertions

```typescript
// ✅ CORRECTO: Const assertions para literales
const TIPOS_LICENCIA = ['DEMO', 'TRIAL', 'LIFETIME', 'SUSCRIPCION'] as const;
type TipoLicencia = (typeof TIPOS_LICENCIA)[number];
```

#### branded Types para IDs

```typescript
// ✅ CORRECTO: Branded types para prevenir mezcla de IDs
type UsuarioId = string & { readonly __brand: 'UsuarioId' };
type LicenciaId = string & { readonly __brand: 'LicenciaId' };

function obtenerUsuario(id: UsuarioId): Promise<Usuario> {
  /* ... */
}

// Esto falla en compilación:
// obtenerUsuario("abc" as LicenciaId); // ❌ Error de tipo
```

---

## 5. Patrones de Diseño Obligatorios

### 5.1 Patrón de Guardia en APIs

**Regla**: Toda ruta API protegida DEBE invocar `requerirPermiso()` en la PRIMERA línea.

```typescript
// ✅ CORRECTO
export async function GET(request: Request) {
  const guardia = await requerirPermiso(request, 'core.usuarios.ver');
  if (guardia instanceof NextResponse) return guardia;

  const { usuario } = guardia;
  // ... lógica de negocio ...
}

// ❌ INCORRECTO
export async function GET(request: Request) {
  const usuario = await obtenerUsuario(request); // Sin verificar permiso
  // ... lógica de negocio ...
}
```

### 5.2 Patrón de Delegación (API → Núcleo)

**Regla**: Las rutas API NO contienen lógica de negocio. Solo validan entrada, invocan guardia y delegan al núcleo.

```typescript
// ✅ CORRECTO: API delega al núcleo
export async function POST(request: Request) {
  const guardia = await requerirPermiso(request, 'core.usuarios.gestionar');
  if (guardia instanceof NextResponse) return guardia;

  try {
    const cuerpo = await request.json();
    const datos = validarDatosCreacionUsuario(cuerpo); // Validación de entrada
    const usuario = await crearUsuario(datos, deps); // Delegación al núcleo
    return NextResponse.json(aUsuario(usuario), { status: 201 });
  } catch (e) {
    if (e instanceof ErrorNegocio) {
      return NextResponse.json({ error: e.codigo }, { status: e.codigoHTTP });
    }
    return NextResponse.json({ error: 'ERROR_INTERNO' }, { status: 500 });
  }
}

// ❌ INCORRECTO: API contiene lógica de negocio
export async function POST(request: Request) {
  const cuerpo = await request.json();
  const hash = await argon2.hash(cuerpo.password); // ❌ Lógica en API
  const usuario = await db.usuario.create({
    /* ... */
  });
  await enviarEmail(usuario.correo); // ❌ Lógica en API
  return NextResponse.json(usuario);
}
```

### 5.3 Patrón de Proyección Pública

**Regla**: Toda entidad expuesta vía API DEBE pasar por una función de proyección que:

- Serializa `Date` a ISO string.
- Serializa `Decimal` a string.
- Excluye campos sensibles (`passwordHash`).
- Retorna un tipo TypeScript específico.

```typescript
// ✅ CORRECTO: Proyección pública
export function aUsuario(u: FilaUsuario): UsuarioPublico {
  return {
    id: u.id,
    nombre: u.nombre,
    correo: u.correo,
    rol: { id: u.rol.id, clave: u.rol.clave, nombre: u.rol.nombre },
    activo: u.activo,
    debeCambiarPassword: u.debeCambiarPassword,
    ultimoAcceso: u.ultimoAcceso?.toISOString() ?? null,
    createdAt: u.createdAt.toISOString(),
  };
}

// ❌ INCORRECTO: Retornar fila de BD directamente
return NextResponse.json(usuario); // Expone passwordHash, objetos Date, etc.
```

### 5.4 Patrón de Manejo de Errores de Negocio

**Regla**: Errores de dominio usan `ErrorNegocio` con código estable y HTTP status.

```typescript
// Definición
export class ErrorNegocio extends Error {
  constructor(
    public codigo: string,
    public codigoHTTP: number,
    mensaje?: string,
  ) {
    super(mensaje ?? codigo);
  }
}

// Uso
export async function crearUsuario(datos: DatosUsuario): Promise<Usuario> {
  const existe = await db.usuario.findUnique({ where: { correo: datos.correo } });
  if (existe) {
    throw new ErrorNegocio('CORREO_DUPLICADO', 409);
  }
  // ...
}
```

### 5.5 Patrón de Transacciones con Reintentos

**Regla**: Toda transacción que pueda enfrentar conflictos de concurrencia DEBE usar `transaccion()` de `src/lib/reintentos.ts`.

```typescript
// ✅ CORRECTO: Transacción con reintentos
import { transaccion } from '@/lib/reintentos';

await transaccion(async (tx) => {
  const secuencia = await tx.secuenciaFolio.update({
    where: { clave: serie },
    data: { ultimo: { increment: 1 } },
  });
  // ...
});

// ❌ INCORRECTO: Transacción directa
await db.$transaction(async (tx) => {
  /* ... */
});
```

### 5.6 Patrón de Referencias Suaves + Snapshots

**Regla**: Las tablas transaccionales NO tienen FK hacia entidades de negocio. Usan referencias suaves + campos snapshot.

```typescript
// ✅ CORRECTO: Referencia suave + snapshot
model Movimiento {
  productoId        String   // Sin FK
  productoSku       String   // Snapshot
  productoNombre    String   // Snapshot
  productoUnidad    String   // Snapshot
  usuarioId         String?  // Sin FK
  usuarioNombre     String?  // Snapshot
}

// ❌ INCORRECTO: FK estricta
model Movimiento {
  productoId   String
  producto     Producto @relation(fields: [productoId], references: [id])
}
```

### 5.7 Patrón de Validación en la Frontera

**Regla**: Toda entrada de usuario DEBE validarse antes de procesarse.

```typescript
// ✅ CORRECTO: Validación explícita
function validarDatosCreacionUsuario(cuerpo: unknown): DatosUsuario {
  if (typeof cuerpo !== 'object' || cuerpo === null) {
    throw new ErrorNegocio('VALIDACION_FALLIDA', 400);
  }

  const { nombre, correo, password, rolId } = cuerpo as any;

  if (typeof nombre !== 'string' || nombre.trim().length < 2) {
    throw new ErrorNegocio('NOMBRE_INVALIDO', 400);
  }

  if (!esCorreoValido(correo)) {
    throw new ErrorNegocio('CORREO_INVALIDO', 400);
  }

  if (!cumplePoliticaPassword(password)) {
    throw new ErrorNegocio('PASSWORD_DEBIL', 400);
  }

  return { nombre: nombre.trim(), correo: correo.trim(), password, rolId };
}
```

---

## 6. Seguridad en el Código

### 6.1 Hash de Contraseñas (Argon2id)

**Regla**: Toda contraseña DEBE hashearse con Argon2id.

```typescript
// ✅ CORRECTO
import { hash, verify } from '@node-rs/argon2';

const PARAMS_ARGON2 = {
  timeCost: 3,
  memoryCost: 65536, // 64 MB
  parallelism: 4,
  hashLength: 32,
  saltLength: 16,
};

export async function hashPassword(password: string): Promise<string> {
  return await hash(password, PARAMS_ARGON2);
}

export async function verifyPassword(password: string, hash: string): Promise<boolean> {
  return await verify(hash, password);
}

// ❌ PROHIBIDO
import bcrypt from 'bcryptjs';
await bcrypt.hash(password, 10); // ❌ No usar bcrypt
```

### 6.2 Manejo de Secretos

**Regla**: Los secretos NUNCA se hardcodean en el código. Siempre vienen de variables de entorno.

```typescript
// ✅ CORRECTO
const AUTH_SECRET = process.env.AUTH_SECRET;
if (!AUTH_SECRET) {
  throw new Error('AUTH_SECRET no configurado');
}

// ❌ PROHIBIDO
const AUTH_SECRET = 'mi-secreto-super-seguro-123'; // ❌ Hardcodeado
```

### 6.3 Validación de JWT

**Regla**: Toda validación de JWT DEBE verificar:

- Firma con clave secreta.
- Expiración (`exp`).
- Audiencia (`aud`).
- Emisor (`iss`).

```typescript
// ✅ CORRECTO
import { jwtVerify } from 'jose';

const { payload } = await jwtVerify(token, secret, {
  audience: 'cig-one-core',
  issuer: 'cig-one-licensing',
});
```

### 6.4 Prevención de Inyección SQL

**Regla**: NUNCA concatenar strings en queries SQL. Usar Prisma ORM o queries parametrizadas.

```typescript
// ✅ CORRECTO: Prisma (parametrizado automáticamente)
await db.usuario.findMany({ where: { correo } });

// ✅ CORRECTO: Query parametrizada
await db.$queryRaw`SELECT * FROM Usuario WHERE correo = ${correo}`;

// ❌ PROHIBIDO: Concatenación
await db.$queryRawUnsafe(`SELECT * FROM Usuario WHERE correo = '${correo}'`);
```

### 6.5 Sanitización de Salida

**Regla**: React escapa automáticamente el contenido en JSX, pero se debe tener cuidado con `dangerouslySetInnerHTML`.

```typescript
// ✅ CORRECTO: React escapa automáticamente
<div>{usuario.nombre}</div>

// ❌ PROHIBIDO: HTML sin sanitizar
<div dangerouslySetInnerHTML={{ __html: usuario.bio }} />
```

### 6.6 Rate Limiting

**Regla**: Endpoints sensibles (login, recuperación de password) DEBEN tener rate limiting.

```typescript
// Configuración en middleware o en la ruta
const rateLimit = {
  login: { max: 5, windowMs: 15 * 60 * 1000 }, // 5 intentos / 15 min
  recuperar: { max: 3, windowMs: 60 * 60 * 1000 }, // 3 intentos / 1 hora
};
```

### 6.7 Cabeceras de Seguridad

**Regla**: Toda respuesta HTTP DEBE incluir cabeceras de seguridad.

```typescript
const CABECERAS_SEGURIDAD = {
  'X-Content-Type-Options': 'nosniff',
  'X-Frame-Options': 'DENY',
  'X-XSS-Protection': '1; mode=block',
  'Referrer-Policy': 'strict-origin-when-cross-origin',
  'Permissions-Policy': 'camera=(), microphone=(), geolocation=()',
  'Content-Security-Policy': "default-src 'self'; script-src 'self' 'nonce-...'",
};
```

### 6.8 Cookies de Sesión

**Regla**: Las cookies de sesión DEBEN tener: `HttpOnly`, `Secure`, `SameSite=Strict`.

```typescript
response.cookies.set('session', jwt, {
  httpOnly: true,
  secure: process.env.NODE_ENV === 'production',
  sameSite: 'strict',
  path: '/',
  maxAge: 60 * 60 * 24, // 24 horas
});
```

---

## 7. Manejo de Errores

### 7.1 Jerarquía de Errores

```typescript
// Error base de aplicación
export class ErrorCIG extends Error {
  constructor(mensaje: string) {
    super(mensaje);
    this.name = 'ErrorCIG';
  }
}

// Error de negocio (esperado, manejable)
export class ErrorNegocio extends ErrorCIG {
  constructor(
    public codigo: string,
    public codigoHTTP: number,
    mensaje?: string,
  ) {
    super(mensaje ?? codigo);
    this.name = 'ErrorNegocio';
  }
}

// Error de validación (entrada inválida)
export class ErrorValidacion extends ErrorNegocio {
  constructor(campo: string, razon: string) {
    super('VALIDACION_FALLIDA', 400, `${campo}: ${razon}`);
    this.name = 'ErrorValidacion';
  }
}

// Error de autorización (permiso insuficiente)
export class ErrorAutorizacion extends ErrorNegocio {
  constructor(permisoRequerido: string) {
    super('PERMISO_INSUFICIENTE', 403, `Permiso requerido: ${permisoRequerido}`);
    this.name = 'ErrorAutorizacion';
  }
}
```

### 7.2 Manejo en Rutas API

```typescript
export async function POST(request: Request) {
  try {
    // ... lógica ...
  } catch (error) {
    // 1. Errores de negocio → respuesta estructurada
    if (error instanceof ErrorNegocio) {
      return NextResponse.json({ error: error.codigo }, { status: error.codigoHTTP });
    }

    // 2. Errores inesperados → log + respuesta genérica
    console.error('Error inesperado:', error);
    registrarAuditoria('ERROR_INTERNO', { error: String(error) });
    return NextResponse.json({ error: 'ERROR_INTERNO' }, { status: 500 });
  }
}
```

### 7.3 Manejo en el Frontend

```typescript
// ✅ CORRECTO: Manejo estructurado de errores de API
try {
  await crearUsuario(datos);
} catch (error) {
  if (error instanceof ErrorApi) {
    switch (error.codigo) {
      case 'CORREO_DUPLICADO':
        toast({ variant: 'destructive', description: t('usuarios.error.correoDuplicado') });
        break;
      case 'PASSWORD_DEBIL':
        toast({ variant: 'destructive', description: t('usuarios.error.passwordDebil') });
        break;
      default:
        toast({ variant: 'destructive', description: t('comun.errorDesconocido') });
    }
  }
}
```

### 7.4 Prohibiciones en Manejo de Errores

| Prohibición                     | Razón               | Alternativa                          |
| ------------------------------- | ------------------- | ------------------------------------ |
| `catch (e) {}` (empty catch)    | Oculta errores      | Al menos loguear: `console.error(e)` |
| `throw "error"` (lanzar string) | Pierde stack trace  | Lanzar instancia de `Error`          |
| `return null` en error          | Ambiguo             | Lanzar error o retornar Result       |
| Mostrar stack trace al usuario  | Fuga de información | Mensaje amigable + log interno       |
| `alert(error.message)`          | UX deficiente       | Toast o modal estructurado           |

---

## 8. Documentación de Código

### 8.1 Comentarios JSDoc Obligatorios

**Regla**: Toda función exportada públicamente DEBE tener JSDoc.

```typescript
/**
 * Crea un nuevo usuario en el sistema.
 *
 * @param datos - Datos del usuario a crear
 * @param deps - Dependencias inyectadas (db, hashPassword, etc.)
 * @returns El usuario creado (sin passwordHash)
 * @throws {ErrorNegocio} CORREO_DUPLICADO si el correo ya existe
 * @throws {ErrorNegocio} ROL_NO_EXISTE si el rolId no es válido
 * @throws {ErrorNegocio} PASSWORD_DEBIL si la contraseña no cumple políticas
 *
 * @example
 * const usuario = await crearUsuario(
 *   { nombre: "Juan", correo: "juan@cig.local", password: "Pass123!", rolId: "rol1" },
 *   { db, hashPassword: argon2Hash, registrarAuditoria }
 * );
 *
 * @see ESPEC-002 para el contrato de API completo
 * @see ADR-011 para el flujo de setup inicial
 */
export async function crearUsuario(
  datos: DatosUsuario,
  deps: DependenciasCreacion,
): Promise<UsuarioPublico> {
  // ...
}
```

### 8.2 Comentarios de Bloque

**Regla**: Secciones importantes del código DEBEN tener comentarios de bloque explicando el "porqué".

```typescript
// ═══════════════════════════════════════════════════════
// VALIDACIÓN DE LICENCIA CON GRACE PERIOD
// Cumplimiento: ADR-002, NIST SP 800-53 SC-28
// ═══════════════════════════════════════════════════════

// Si el servidor de licencias no responde, usamos la licencia en caché
// por hasta 72 horas (grace period). Esto previene bloqueos operativos
// por problemas de red ajenos al sistema, manteniendo el control del
// proveedor mediante la revocación explícita.
if (horasDesdeUltimaValidacion < GRACE_PERIOD_HORAS) {
  return { estado: 'GRACE_PERIOD' };
}
```

### 8.3 Comentarios Prohibidos

| Prohibición                        | Razón          | Alternativa                     |
| ---------------------------------- | -------------- | ------------------------------- |
| Comentarios que describen lo obvio | Ruido          | Código autoexplicativo          |
| Código comentado                   | Deuda técnica  | Eliminar o documentar en ADR    |
| `// TODO:` sin issue asociado      | Se pierde      | `// TODO(STR-123): descripción` |
| Comentarios en idiomas mezclados   | Inconsistencia | Solo español (o solo inglés)    |

```typescript
// ❌ INCORRECTO: Comenta lo obvio
// Incrementa el contador
contador++;

// ❌ INCORRECTO: Código comentado
// const oldLogic = calculateOld();
// if (oldLogic) { ... }

// ✅ CORRECTO: Explica el "porqué"
// Usamos transacción SERIALIZABLE para prevenir condiciones de carrera
// en la emisión de folios monotónicos (ADR-004)
await transaccion(
  async (tx) => {
    /* ... */
  },
  { isolation: 'SERIALIZABLE' },
);
```

---

## 9. Pruebas

### 9.1 Pirámide de Pruebas

```
        ╱╲
       ╱  ╲      Pruebas E2E (Python, scripts)
      ╱ E2E╲     - Flujos completos contra API real
     ╱──────╲    - 5-10% del total
    ╱        ╲
   ╱ Integrac.╲   Pruebas de Integración
  ╱────────────╲  - Módulos completos con BD de prueba
 ╱              ╲ - 15-20% del total
╱────────────────╲
│                  │
│   Unitarias      │  Pruebas Unitarias (Vitest)
│                  │  - Funciones puras de núcleo
│                  │  - Validaciones, proyecciones
│                  │  - 70-80% del total
╰──────────────────╯
```

### 9.2 Convenciones de Nombres de Pruebas

```typescript
describe('crearUsuario', () => {
  describe('cuando los datos son válidos', () => {
    it('debe crear el usuario y retornarlo sin passwordHash', async () => {
      // ...
    });

    it('debe registrar evento de auditoría USUARIO_CREADO', async () => {
      // ...
    });
  });

  describe('cuando el correo ya existe', () => {
    it('debe lanzar ErrorNegocio con código CORREO_DUPLICADO', async () => {
      // ...
    });
  });

  describe('cuando la contraseña es débil', () => {
    it('debe lanzar ErrorNegocio con código PASSWORD_DEBIL', async () => {
      // ...
    });
  });
});
```

### 9.3 Patrón AAA (Arrange-Act-Assert)

```typescript
it("debe crear el usuario exitosamente", async () => {
  // Arrange (preparar)
  const datos = { nombre: "Juan", correo: "juan@cig.local", password: "Pass123!", rolId: "rol1" };
  const dbMock = crearDbMock();

  // Act (ejecutar)
  const resultado = await crearUsuario(datos, { db: dbMock, ... });

  // Assert (verificar)
  expect(resultado.correo).toBe("juan@cig.local");
  expect(resultado).not.toHaveProperty("passwordHash");
  expect(dbMock.usuario.create).toHaveBeenCalled();
});
```

### 9.4 Cobertura Mínima

| Componente                      | Cobertura Mínima   |
| ------------------------------- | ------------------ |
| Lógica de negocio (`nucleo.ts`) | 90%                |
| Validaciones                    | 95%                |
| Utilidades (`src/lib/`)         | 85%                |
| Rutas API                       | 70% (mediante E2E) |
| Componentes UI                  | 50% (mediante E2E) |

### 9.5 Pruebas de Seguridad Obligatorias

Cada módulo debe incluir pruebas que verifiquen:

- Autenticación requerida en endpoints protegidos.
- Autorización granular (permisos).
- Validación de entrada (rechazo de datos malformados).
- Prevención de fuerza bruta (rate limiting).
- Manejo seguro de errores (no fuga de información).

```typescript
describe('seguridad', () => {
  it('debe retornar 401 si no hay sesión', async () => {
    /* ... */
  });
  it('debe retornar 403 si el usuario no tiene permiso', async () => {
    /* ... */
  });
  it('debe rechazar SQL injection en campos de texto', async () => {
    /* ... */
  });
  it('debe rechazar XSS en campos de texto', async () => {
    /* ... */
  });
});
```

---

## 10. Git y Control de Versiones

### 10.1 Convención de Commits (Conventional Commits)

```
<tipo>(<alcance>): <descripción corta>

[cuerpo opcional]

[pie opcional]
```

**Tipos**:

- `feat`: Nueva funcionalidad.
- `fix`: Corrección de bug.
- `docs`: Solo documentación.
- `style`: Formato, puntos y comas, etc. (sin cambio de lógica).
- `refactor`: Refactorización sin cambio de funcionalidad.
- `test`: Agregar o corregir pruebas.
- `chore`: Tareas de mantenimiento (dependencias, CI, etc.).
- `perf`: Mejora de performance.
- `security`: Corrección de seguridad.

**Alcances sugeridos**:

- `core`: Core del sistema.
- `auth`: Autenticación.
- `licencias`: Sistema de licencias.
- `modulos`: Sistema de módulos.
- `manufacturing`: Módulo Manufacturing.
- `ui`: Componentes de UI.

**Ejemplos**:

```
feat(core): agregar sistema de bootstrap remoto con firma criptográfica

Implementa ADR-003. El Core ahora obtiene URLs de configuración desde
un servidor central firmado con ECDSA P-256, con caché local de 7 días.

Cumplimiento: OWASP ASVS 8.3, NIST SP 800-53 SI-7
Closes #42
```

```
fix(licencias): corregir cálculo de grace period cuando hay cambio de horario

El cálculo de horas desde la última validación no consideraba cambios de
horario de verano/invierno, causando bloqueos prematuras en modo solo lectura.

Fixes #78
```

### 10.2 Ramas

| Rama                    | Propósito                           | Ciclo de Vida |
| ----------------------- | ----------------------------------- | ------------- |
| `main`                  | Código en producción                | Permanente    |
| `develop`               | Integración de features             | Permanente    |
| `feature/<descripcion>` | Nuevas funcionalidades              | Efímera       |
| `fix/<descripcion>`     | Corrección de bugs                  | Efímera       |
| `hotfix/<descripcion>`  | Correcciones urgentes en producción | Efímera       |
| `release/<version>`     | Preparación de release              | Efímera       |

### 10.3 Pull Requests

Todo PR debe incluir:

- Descripción clara del cambio.
- Referencia a issues relacionados.
- Lista de verificación (checklist).
- Evidencia de pruebas (screenshots, logs).
- ADRs actualizados si aplica.

### 10.4 Reglas de Merge

- `main` solo acepta merge desde `release/*` o `hotfix/*`.
- `develop` acepta merge desde `feature/*` y `fix/*`.
- Todo merge requiere:
  - Al menos 1 aprobación.
  - Todas las pruebas pasando.
  - Sin conflictos.
  - Build exitoso.

### 10.5 Versionado Semántico (SemVer 2.0.0)

```
MAJOR.MINOR.PATCH

MAJOR: Cambios incompatibles en API.
MINOR: Nuevas funcionalidades compatibles.
PATCH: Correcciones de bugs compatibles.
```

**Ubicación de la versión**: Únicamente en `package.json`. Todos los demás lugares la leen.

---

## 11. Performance

### 11.1 Consultas a Base de Datos

**Regla**: Minimizar consultas N+1. Usar `include` de Prisma.

```typescript
// ✅ CORRECTO: Una sola consulta con include
const usuarios = await db.usuario.findMany({
  include: { rol: true },
});

// ❌ INCORRECTO: N+1 consultas
const usuarios = await db.usuario.findMany();
for (const usuario of usuarios) {
  usuario.rol = await db.rol.findUnique({ where: { id: usuario.rolId } });
}
```

### 11.2 Paginación

**Regla**: Toda lista potencialmente grande DEBE paginarse.

```typescript
// ✅ CORRECTO: Paginación con cursor
const usuarios = await db.usuario.findMany({
  skip: (pagina - 1) * porPagina,
  take: porPagina,
  orderBy: { createdAt: 'desc' },
});
```

### 11.3 Caché

**Regla**: Datos que cambian poco y se leen mucho DEBEN cachearse.

```typescript
// Ejemplo: Configuración de bootstrap (caché de 7 días)
const cache = await db.configuracion.findUnique({ where: { clave: 'BOOTSTRAP_CONFIG' } });
if (cache && !haExpirado(cache)) {
  return JSON.parse(cache.valor);
}
```

### 11.4 Lazy Loading de Módulos

**Regla**: Los módulos descargados se cargan bajo demanda.

```typescript
// ✅ CORRECTO: Dynamic import
const ModuloManufacturing = dynamic(() => import('./modulos/manufacturing'));
```

### 11.5 Optimización de Imágenes

**Regla**: Usar `next/image` para todas las imágenes.

```typescript
// ✅ CORRECTO
import Image from "next/image";
<Image src="/logo.png" alt="Logo" width={200} height={100} />

// ❌ PROHIBIDO
<img src="/logo.png" alt="Logo" />
```

---

## 12. Anti-patrones Prohibidos

### 12.1 Lista Negra de Anti-patrones

| Anti-patrón                    | Por qué es malo                          | Alternativa                         |
| ------------------------------ | ---------------------------------------- | ----------------------------------- |
| **God Object**                 | Clase/módulo que hace todo               | Dividir en responsabilidades únicas |
| **Magic Numbers**              | Números sin nombre en el código          | Constantes con nombres descriptivos |
| **Dead Code**                  | Código que nunca se ejecuta              | Eliminar (Git lo conserva)          |
| **Cargo Cult**                 | Copiar código sin entenderlo             | Entender antes de copiar            |
| **Golden Hammer**              | Usar una solución para todo              | Elegir la herramienta adecuada      |
| **Premature Optimization**     | Optimizar antes de medir                 | Medir, luego optimizar              |
| **Reinvent the Wheel**         | Reimplementar lo que ya existe           | Usar librerías establecidas         |
| **Shotgun Surgery**            | Un cambio requiere tocar muchos archivos | Mejorar cohesión                    |
| **Feature Envy**               | Método que usa más datos de otra clase   | Mover el método                     |
| **Long Parameter List**        | Funciones con muchos parámetros          | Objeto de parámetros                |
| **Boolean Blindness**          | `Boolean` sin semántica                  | Branded types o enums               |
| **Stringly Typed**             | Usar strings en lugar de tipos           | Enums o tipos discriminados         |
| **Comment-Driven Development** | Escribir comentarios antes que código    | Código autoexplicativo              |
| **Copy-Paste Programming**     | Duplicar código                          | Extraer a función/módulo            |
| **Hardcoded Credentials**      | Credenciales en el código                | Variables de entorno                |
| **God Component**              | Componente React gigante                 | Dividir en sub-componentes          |
| **Prop Drilling**              | Pasar props por muchos niveles           | Context o estado global             |
| **Callback Hell**              | Anidación excesiva de callbacks          | async/await                         |
| **Global State Abuse**         | Estado global para todo                  | Estado local cuando sea posible     |
| **Implicit Coercion**          | `==` en lugar de `===`                   | Siempre `===`                       |

### 12.2 Prohibiciones Específicas de CIG ONE

| Prohibición                           | Razón                           | Referencia                      |
| ------------------------------------- | ------------------------------- | ------------------------------- |
| Usar `Float`/`Double` para cantidades | Errores de redondeo             | ADR-006                         |
| Usar `db.$transaction` directo        | No maneja reintentos            | ADR-004                         |
| FK hacia entidades de negocio         | Rompe ledger inmutable          | ADR-008                         |
| Lógica de negocio en rutas API        | Viola SRP                       | ESPEC-008 §5.2                  |
| Hardcodear URLs de configuración      | Viola ADR-003                   | ADR-003                         |
| Omitir `requerirPermiso` en APIs      | Viola control de acceso         | ADR-005                         |
| Texto hardcodeado en UI               | Viola i18n                      | ADR-014                         |
| Almacenar contraseñas en texto plano  | Viola OWASP ASVS 2.4            | ADR-007                         |
| Usar `bcrypt`                         | Inferior a Argon2id             | Actualización stack             |
| Retornar filas de BD directamente     | Expone campos sensibles         | ESPEC-008 §5.3                  |
| Ignorar errores (`catch {}`)          | Oculta bugs                     | ESPEC-008 §7                    |
| Usar `Math.random()` para seguridad   | No es criptográficamente seguro | Usar `crypto.randomBytes`       |
| Logs con datos sensibles              | Fuga de información             | NUNCA loguear passwords, tokens |

---

## 13. Checklist de Revisión de Código

### 13.1 Checklist Pre-Merge

#### Funcionalidad

- [ ] El código cumple con los requisitos especificados.
- [ ] Los casos de uso happy path funcionan correctamente.
- [ ] Los casos de error se manejan apropiadamente.
- [ ] No hay regresiones en funcionalidad existente.

#### SOLID y Diseño

- [ ] SRP: Cada archivo tiene una única responsabilidad.
- [ ] OCP: El código es extensible sin modificación.
- [ ] LSP: Los subtipos son sustituibles.
- [ ] ISP: Las interfaces están segregadas.
- [ ] DIP: Se depende de abstracciones.

#### Seguridad

- [ ] Toda ruta API tiene guardia `requerirPermiso`.
- [ ] Las contraseñas se hashean con Argon2id.
- [ ] No hay secretos hardcodeados.
- [ ] No hay vulnerabilidades de inyección (SQL, XSS, CSRF).
- [ ] Las cookies de sesión tienen `HttpOnly`, `Secure`, `SameSite=Strict`.
- [ ] Las cabeceras de seguridad están presentes.
- [ ] Rate limiting aplicado en endpoints sensibles.
- [ ] No se loguean datos sensibles.

#### Integridad de Datos

- [ ] Cantidades usan `Decimal`/`NUMERIC`, no `Float`.
- [ ] Las validaciones están en la frontera (entrada HTTP).
- [ ] Las transacciones usan `transaccion()` de `reintentos.ts`.
- [ ] Las referencias a entidades de negocio son suaves + snapshots.
- [ ] Los folios son monotónicos (ADR-004).

#### Tipado

- [ ] No hay uso de `any`.
- [ ] No hay `@ts-ignore` o `@ts-nocheck`.
- [ ] No hay non-null assertions (`!`) sin justificación.
- [ ] Los tipos están bien definidos y documentados.

#### Pruebas

- [ ] Pruebas unitarias para lógica de negocio.
- [ ] Pruebas de seguridad (auth, permisos, inyección).
- [ ] Cobertura mínima alcanzada.
- [ ] Pruebas E2E para flujos críticos.

#### Documentación

- [ ] JSDoc en funciones exportadas.
- [ ] Comentarios explican el "porqué", no el "qué".
- [ ] ADRs actualizados si aplica.
- [ ] README actualizado si hay cambios de uso.

#### Performance

- [ ] No hay consultas N+1.
- [ ] Listas grandes están paginadas.
- [ ] Datos poco cambiantes están en caché.
- [ ] Imágenes usan `next/image`.

#### Convenciones

- [ ] Nombres siguen las convenciones (sección 2).
- [ ] Estructura de archivos sigue el estándar (sección 3).
- [ ] Commits siguen Conventional Commits.
- [ ] No hay código comentado sin justificación.

#### i18n

- [ ] Todos los textos visibles pasan por el diccionario.
- [ ] Claves agregadas en ambos idiomas (ES/EN).

#### Auditoría

- [ ] Operaciones críticas registran eventos en `EventoAuditoria`.
- [ ] Los eventos incluyen usuario, IP y datos relevantes.

### 13.2 Criterios de Aceptación para Agentes de IA

Cuando un agente de IA genera código, debe cumplir:

1. **Compilación**: `bun run build` sin errores.
2. **Lint**: `bun run lint` sin errores.
3. **Tipado**: `bun run typecheck` sin errores.
4. **Pruebas**: `bun run test` con todas las pruebas pasando.
5. **Cobertura**: Cobertura mínima alcanzada.
6. **Documentación**: JSDoc completo en funciones públicas.
7. **Seguridad**: Sin vulnerabilidades conocidas (verificar con `bun audit`).

---

## 14. Cumplimiento Normativo

Esta especificación cumple con:

| Estándar               | Sección  | Aplicación                                |
| ---------------------- | -------- | ----------------------------------------- |
| **ISO/IEC 27001:2022** | A.8.15   | Integridad de datos impuesta por el motor |
| **ISO/IEC 27001:2022** | A.8.25   | Desarrollo seguro de software             |
| **ISO/IEC 27001:2022** | A.8.28   | Uso seguro de criptografía                |
| **ISO/IEC 27001:2022** | A.8.29   | Pruebas de seguridad                      |
| **NIST SP 800-53**     | SI-10    | Validación de información                 |
| **NIST SP 800-53**     | SI-7     | Integridad de software                    |
| **NIST SP 800-53**     | CM-5     | Control de acceso a software              |
| **NIST SP 800-53**     | AU-2     | Registro de eventos                       |
| **NIST SP 800-63B**    | §5.1.1.2 | Almacenamiento de contraseñas (Argon2id)  |
| **OWASP ASVS**         | 2.4.3    | Hash de contraseñas                       |
| **OWASP ASVS**         | 3.3.1    | Gestión de sesiones                       |
| **OWASP ASVS**         | 4.1      | Control de acceso                         |
| **OWASP ASVS**         | 5.1      | Validación de entrada                     |
| **OWASP ASVS**         | 5.3      | Cadena de suministro de software          |
| **OWASP ASVS**         | 7.1      | Registro de auditoría                     |
| **OWASP ASVS**         | 8.3      | Integridad de configuraciones remotas     |

---

## 15. Glosario

| Término                | Definición                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------ |
| **ADR**                | Architecture Decision Record. Documento que captura una decisión arquitectónica.                 |
| **Branded Type**       | Tipo TypeScript con una "marca" que lo distingue de otros tipos estructuralmente iguales.        |
| **Fail-Fast**          | Principio donde el sistema falla inmediatamente ante condiciones inválidas.                      |
| **Grace Period**       | Período de gracia donde el sistema opera con caché local si el servidor no responde.             |
| **Ledger Inmutable**   | Registro histórico que no puede modificarse ni eliminarse.                                       |
| **Núcleo (nucleo.ts)** | Módulo que contiene la lógica de negocio pura.                                                   |
| **Proyección Pública** | Función que transforma una entidad interna en una representación segura para exponer vía API.    |
| **Referencia Suave**   | Campo que almacena un ID sin Foreign Key de base de datos.                                       |
| **Snapshot**           | Copia de datos relevantes al momento de un evento, almacenada para preservar contexto histórico. |
| **Type Guard**         | Función que verifica el tipo de un valor en runtime y estrecha el tipo en TypeScript.            |

---

## 16. Historial de Cambios

| Versión | Fecha      | Autor        | Descripción     |
| ------- | ---------- | ------------ | --------------- |
| 1.0.0   | 2026-12-04 | CIG ONE Team | Versión inicial |
