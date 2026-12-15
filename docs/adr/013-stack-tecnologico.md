# ADR-013: Stack Tecnológico (Next.js 16, Bun, TypeScript)

## Estado

**✅ Aceptado (2026-12-04)**

## Contexto

CIG ONE requiere un stack tecnológico que:

- Soporte Server-Side Rendering (SSR) para SEO y performance.
- Tenga un ecosistema maduro y ampliamente soportado.
- Permita desarrollo rápido con herramientas modernas.
- Sea compatible con los requisitos de seguridad y performance del sistema.

## Decisión

Adoptar el siguiente stack tecnológico:

### Frontend y Backend

- **Next.js 16** (App Router): Framework de React con SSR, API routes y optimizaciones de performance.
- **React 19**: Librería de UI para construir interfaces de usuario.
- **TypeScript estricto**: Tipado estático para prevenir errores en tiempo de compilación.

### Persistencia

- **Prisma ORM**: ORM type-safe para TypeScript.
- **PostgreSQL 16+**: Motor de base de datos relacional.

### UI y Estilos

- **Tailwind CSS 4**: Framework de CSS utility-first.
- **shadcn/ui**: Componentes de UI accesibles y personalizables.

### Autenticación y Seguridad

- **jose**: Librería para manejo de JWT.
- **Argon2id**: Librería para hash de contraseñas, @node-rs/argon2.
- timeCost: 3 (iteraciones)
- memoryCost: 65536 (64 MB)
- parallelism: 4
- hashLength: 32 (bytes)
- saltLength: 16 (bytes)

### Estado y Datos

- **React Query**: Gestión de estado del servidor y cache.
- **React Table**: Tablas de datos con sorting, filtering y pagination.

### Runtime

- **Bun**: Runtime de JavaScript/TypeScript rápido y compatible con Node.js.
- **Node.js 24**: Runtime alternativo (soportado pero no recomendado).

## Consecuencias

### Positivas

- **Performance**: Next.js y Bun ofrecen performance superior a alternativas.
- **Productividad**: TypeScript y Prisma previenen errores y aceleran el desarrollo.
- **Ecosistema**: Ampliamente soportado por la comunidad y proveedores de hosting.

### Negativas

- **Curva de aprendizaje**: Next.js App Router y Bun son relativamente nuevos y pueden requerir adaptación.
  - **Mitigación**: Documentación extensa y ejemplos de código.

### Riesgos

- **Vendor lock-in**: Dependencia de Next.js y Bun.
  - **Mitigación**: Uso de estándares web (React, TypeScript) para facilitar migración si es necesario.

## Cumplimiento Normativo

- **ISO/IEC 27001 A.8.15**: Uso de tecnologías seguras y ampliamente soportadas.
- **OWASP ASVS**: Compatible con todas las prácticas de seguridad recomendadas.

## Alternativas Consideradas y Rechazadas

1. **Vue.js / Nuxt**: Rechazado porque el equipo tiene más experiencia con React y Next.js.
2. **Node.js (en lugar de Bun)**: Soportado como alternativa, pero Bun ofrece mejor performance.
3. **TypeORM (en lugar de Prisma)**: Rechazado porque Prisma ofrece mejor type-safety y experiencia de desarrollo.
