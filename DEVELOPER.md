# Datos del Desarrollador

## Proyecto

| Campo | Detalle |
|---|---|
| **Proyecto** | CIG ONE (incluye CIG CORE y los módulos CIG-MANUFACTURING, CIG-IQC, CIG-SUPPLY, CIG-INVENTORY, CIG-ENGINEERING y CIG-MAINTENANCE) |
| **Naturaleza** | Software propietario y privado |
| **Estado** | Pendiente de inicio de implementación |

## Desarrollador y Titular

| Campo | Detalle |
|---|---|
| **Nombre** | Emmanuel Caballero de la Rosa |
| **Rol** | Arquitecto y desarrollador principal |
| **Ubicación** | Tijuana, Baja California, México |

## Contacto

| Medio | Dirección |
|---|---|
| **Correo principal** | emmanuel@emmanuel-mx.com |
| **Correo alterno** | caballeroemanuel966@gmail.com |

## Titularidad y Relación con CABALLERO INDUSTRIAL GROUP

- Este proyecto es **propiedad exclusiva y privada** del desarrollador arriba indicado.
- **CABALLERO INDUSTRIAL GROUP (CIG)** es el destinatario previsto del ecosistema y una posible cesionaria de los derechos.
- **Ninguna cesión, licencia o transferencia de derechos a CIG existe ni se presume** hasta que se formalice mediante un convenio escrito, firmado por ambas partes, conforme a la legislación aplicable.
- Mientras no exista dicho convenio, CIG no adquiere derechos de propiedad, de uso ni de explotación sobre el proyecto, su código fuente ni su documentación.

## Documentos Legales

- [`LICENSE`](./LICENSE): licencia propietaria y términos de uso.
- [`COPYRIGHT.md`](./COPYRIGHT.md): aviso de derechos de autor.

-  Cualquier solicitud debe enviarse por escrito a los correos de contacto indicados. Ninguna
- respuesta   informal, verbal o por mensajería constituye autorización.

## Estructura de Documentación

El proyecto cuenta con un mapa de documentación organizado en tres jerarquías:

1. **`especificaciones/`** (8 specs técnicas + 1 índice): Especificaciones base del sistema, esquema de BD, flujos críticos, estándares de código, testing strategy, etc.
2. **`docs/adr/`** (15 ADRs + 1 arquitectura): Decisiones arquitectónicas clave, todas referenciando las specs de origen.
3. **Root-level**: `DEVELOPER.md` y `COPYRIGHT.md`.

### Mapeo Spec ↔ ADR (resumen)

| ADR | Especs Referenciadas |
|-----|---------------------|
| ADR-001 | espec-001, espec-002 |
| ADR-005 | espec-003 |
| ADR-006 | espec-001 |
| ADR-015 | espec-004, espec-006, espec-008 |
| [Ver reporte completo](./documentation_map.md) |

## Guía de Desarrollo Rápido

### Prerequisites

- Node.js 20+ (recomendado nvm para versión management)
- Supabase account + proyecto creado
- Cuenta OpenAI (opcional, para búsquedas semánticas)

### Setup Local

```bash
# 1. Clonar repositorio
git clone <repo-url>
cd cig-one

# 2. Instalar dependencias
npm install  # o pnpm install / yarn

# 3. Configurar variables de entorno
cp .env.example .env.local
# Editar .env.local con:
# - NEXT_PUBLIC_SUPABASE_URL
# - NEXT_PUBLIC_SUPABASE_ANON_KEY
# - OPENAI_API_KEY (si se usa búsquedas semánticas)

# 4. Levantar Supabase local
npx supabase start

# 5. Ejecutar desarrollo
npm run dev
# La aplicación estará en http://localhost:3000
```

### Scripts Disponibles

| Comando | Descripción |
|---------|-------------|
| `npm run dev` | Iniciar modo desarrollo con hot-reload |
| `npm run build` | Build de producción |
| `npm run lint` | Lint TypeScript + JSX/TSX |
| `npm run test` | Ejecutar test suite |
| `npm run test:coverage` | Test con reporte de cobertura |
| `npm run supabase:start` | Levantar Supabase local |
| `npm run supabase:stop` | Detener Supabase local |
| `npm run supabase:generate` | Generar Typescript types desde Supabase |

### Convenciones del Proyecto

- **TypeScript estricto**: `noImplicitAny: true`, `strict: true`
- **Componentes**: shadcn/ui + Tailwind CSS, mobile-first
- **Enrutamiento**: Next.js 14 App Router
- **Autenticación**: NextAuth.js + Supabase RLS
- **Estados**: React Query para data fetching global
- **Commit messages**: Conventional Commits format
- **Ramas**: main (production), develop (staging), feature/*

### Flujo de Trabajo Git

```bash
# Ramas de trabajo
git checkout -b feature/nueva-funcionalidad develop

# Desarrollo + commits
git add .
git commit -m "feat: describir cambio"

# Pull request
git push origin feature/nueva-funcionalidad
# Crear PR en GitHub, asignar reviewers

# Merge cuando tests verdes
git checkout develop
git merge --no-ff feature/nueva-funcionalidad
git push origin develop
```

### Puntos de Entrada

| Ruta | Descripción |
|------|-------------|
| `/` | Página principal, lista de mercados destacados |
| `/market/[id]` | Detalle de mercado individual |
| `/create` | Formulario para crear nuevo mercado |
| `/login` | Página de autenticación |
| `/profile` | Perfil de usuario (requiere auth) |

### Dependencias Clave (package.json)

- `next`: Framework React 14+
- `supabase`: Client + server SDK
- `zod`: Validación de schemas
- `react-react-query`: Data fetching y caching
- `tailwindcss`: Estilos utility-first
- `shadcn-ui`: Componentes de UI accesibles
- `@playwright/test`: E2E testing framework

## Primeros Pasos Recomendados

1. **Explorar la documentación**: Revisar `documentation_map.md` para entender el mapa completo
2. **Revisar ADRs**: Leer los ADRs relevantes antes de tomar decisiones de implementación
3. **Levantar Supabase**: `npm run supabase:start` y explorar las tables automáticas generadas
4. **Probar el setup**: `npm run dev` y verificar que la página carga sin errores
5. **Ejecutar tests**: `npm run test` para asegurar que el baseline está verde