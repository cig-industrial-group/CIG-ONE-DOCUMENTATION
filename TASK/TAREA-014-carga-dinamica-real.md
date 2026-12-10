# 📝 TAREA-014: ADR-016 + Implementación de Carga Dinámica Real

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Stack**: Next.js 16, React 19, TypeScript, Bun.

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Carga Verdaderamente Dinámica**: El Core no debe modificarse para añadir un módulo nuevo.
2. **Aislamiento de Fallos**: Un módulo defectuoso no debe colgar el Core.
3. **Compatibilidad con Bundler**: La solución debe funcionar con Next.js/Turbopack.

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Hardcodear módulos en el Core (como se hizo en TAREA-008 con `MODULE_REGISTRY`).
- 🚫 Usar `eval()` o inyección de scripts no auditados.
- 🚫 Permitir que un módulo acceda al DOM global sin aislamiento.

## 🎯 MISIÓN
Decidir e implementar la estrategia de carga dinámica de módulos. La opción recomendada es **Bun Workspace + `import()` con patrón conocido**, donde los módulos se instalan como paquetes npm enlazados y el Core los importa dinámicamente usando una convención de nombres.

## 📁 ARCHIVOS ESPERADOS
```text
/src/core/modules
├── services/
│   └── module-loader.service.ts
└── ui/
    ├── DynamicModuleLoader.tsx
    └── ModuleErrorBoundary.tsx

/docs/adr
└── 016-carga-dinamica-modulos.md
```

## 📋 IMPLEMENTACIÓN DETALLADA

**`docs/adr/016-carga-dinamica-modulos.md`** (contenido completo, ADR aceptado el 2026-12-10):

````markdown
# ADR-016: Estrategia de Carga Dinámica de Módulos

## Estado
**✅ Aceptado (2026-12-10)**

## Contexto
CIG ONE requiere una estrategia de carga dinámica de módulos que garantice:

- **Desacoplamiento**: El Core no debe modificarse para añadir un módulo nuevo.
- **Aislamiento de fallos**: Un módulo defectuoso no debe colgar el Core ni otros módulos.
- **Compatibilidad con bundler**: La solución debe funcionar con Next.js 16 y Turbopack.
- **Seguridad**: Solo módulos firmados y validados pueden ejecutarse.

**Problema técnico**: Next.js (y cualquier bundler basado en Webpack/Turbopack) **no puede hacer `import()` con rutas 100% arbitrarias en runtime**. El bundler necesita conocer los posibles módulos en tiempo de build para realizar tree-shaking y code-splitting.

## Decisión
Adoptar **Bun Workspace + `import()` con patrón conocido**.

### 1. Estructura de Workspace
```text
/
├── packages/
│   ├── core/                    # Core de CIG ONE
│   ├── module-sdk/              # SDK para desarrollo de módulos
│   └── modulos/
│       ├── mod-manufacturing/   # @cig-one/mod-manufacturing
│       ├── mod-iqc/             # @cig-one/mod-iqc
│       └── mod-supply/          # @cig-one/mod-supply
├── modulos-activos/             # Módulos descargados en runtime
└── bun.lock
```

### 2. Convención de Nombres
- Todo módulo se publica como `@cig-one/mod-<clave>` (ej: `@cig-one/mod-manufacturing`).
- El Core importa módulos usando el patrón: `import(@cig-one/mod-${clave})`.
- Bun resuelve estos imports en tiempo de ejecución sin necesidad de rebuild del Core.

### 3. Flujo de Carga
1. El usuario solicita instalar un módulo desde el registry oficial.
2. El Core descarga el `.tar.gz`, valida SHA-256 y firma ECDSA P-256 (ESPEC-007).
3. El módulo se extrae a `modulos-activos/<clave>/`.
4. El Core ejecuta `bun link @cig-one/mod-<clave>` para enlazar el módulo al workspace.
5. El Core invoca `import(@cig-one/mod-<clave>)` para cargar el módulo dinámicamente.
6. El módulo registra sus rutas, permisos y traducciones en el Core vía SDK.

### 4. Aislamiento de Fallos
- Cada módulo se carga dentro de un `ErrorBoundary` de React.
- Si un módulo lanza un error de renderizado, el `ErrorBoundary` lo captura y muestra un fallback.
- El Core y otros módulos continúan operando normalmente.

### 5. Compatibilidad con Next.js
- Next.js puede analizar estáticamente el patrón `import(@cig-one/mod-${clave})` porque el sufijo es predecible.
- Durante el build, Next.js genera chunks separados para cada módulo conocido en el workspace.
- En runtime, el Core selecciona el chunk correcto basado en la `clave` del módulo solicitado.

## Consecuencias

### Positivas
- **Desacoplamiento real**: El Core no necesita modificarse para añadir módulos nuevos (solo se enlazan vía `bun link`).
- **Actualizaciones independientes**: Cada módulo puede actualizarse sin redeployar el Core.
- **Aislamiento de fallos**: Un módulo defectuoso no afecta al Core ni a otros módulos.
- **Seguridad**: Solo módulos firmados y validados pueden enlazarse y ejecutarse.
- **Escalabilidad**: Nuevos módulos se agregan sin modificar el código del Core.

### Negativas
- **Complejidad inicial**: Requiere configurar Bun Workspace y el sistema de enlace de módulos.
  - **Mitigación**: Scripts automatizados (`scripts/link-module.sh`) que simplifican el proceso.
- **Dependencia de Bun**: El sistema depende de Bun como runtime y package manager.
  - **Mitigación**: Bun es estable y tiene soporte a largo plazo. Si es necesario, se puede migrar a npm/yarn workspaces.
- **Tamaño del bundle**: Cada módulo añade código al bundle total.
  - **Mitigación**: Next.js realiza code-splitting automático, cargando solo los módulos solicitados.

### Riesgos
- **Conflicto de dependencias**: Dos módulos pueden requerir versiones incompatibles de una misma librería.
  - **Mitigación**: Bun Workspace resuelve dependencias de forma centralizada. Si hay conflictos, se documentan en el manifiesto del módulo y se validan antes de la instalación.
- **Módulos maliciosos**: Un atacante podría distribuir un módulo firmado que contenga código malicioso.
  - **Mitigación**: Validación estricta de firma criptográfica (ECDSA P-256) + revisión manual de módulos críticos antes de distribuirlos.
- **Fallo en el enlace**: Si `bun link` falla, el módulo no puede cargarse.
  - **Mitigación**: Scripts de instalación con validación de enlace y rollback automático si falla.

## Cumplimiento Normativo

- **ISO/IEC 27001 A.8.15**: Integridad de software impuesta por validación criptográfica de módulos descargados.
- **NIST SP 800-53 CM-5**: Control de acceso a la descarga de software (solo módulos licenciados pueden descargarse).
- **NIST SP 800-53 SI-7**: Protección de la integridad del software (validación de hash y firma antes de ejecutar).
- **OWASP ASVS 5.3**: Protección de la cadena de suministro de software (validación de integridad y autenticidad).

## Alternativas Consideradas y Rechazadas

1. **Module Federation de Webpack**: 
   - **Rechazado** porque añade complejidad significativa a la configuración de Next.js y requiere modificar el `next.config.ts` para cada módulo nuevo. Además, no es compatible con Turbopack (el bundler por defecto de Next.js 16).

2. **Iframe / Micro-frontends con single-spa**: 
   - **Rechazado** porque fragmenta la experiencia de usuario (cada módulo se renderiza en un iframe separado), dificulta la navegación entre módulos y complica la gestión de estado global.

3. **Server-Side Rendering del módulo**: 
   - **Rechazado** porque requiere que cada módulo exponga una API REST completa y el Core renderice sus vistas vía fetch. Esto duplica la lógica de negocio (cliente y servidor) y aumenta la latencia.

4. **Importación estática hardcodeada** (como se hizo inicialmente en TAREA-008): 
   - **Rechazado** porque viola el principio de desacoplamiento: cada vez que se añade un módulo nuevo, hay que modificar el Core para añadirlo al `MODULE_REGISTRY`. Esto convierte al Core en un monolito encubierto.

5. **`eval()` o inyección de scripts en runtime**: 
   - **Rechazado** porque es una vulnerabilidad de seguridad crítica (XSS) y viola los principios de defensa en profundidad. Además, no es compatible con Content Security Policy (CSP).

````

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ El ADR-016 documenta la decisión de usar Bun Workspace + `import()` con patrón conocido.
2. ✅ `ModuleLoaderService.loadModule()` importa dinámicamente usando `import(@cig-one/mod-${clave})`.
3. ✅ Los módulos se registran en `routeRegistry` al cargarse.
4. ✅ `DynamicModuleLoader` usa `next/dynamic` para carga diferida y está envuelto en `ModuleErrorBoundary`.
5. ✅ Si un módulo falla al cargar, no afecta a otros módulos (aislamiento de fallos).

## 📚 REFERENCIAS NORMATIVAS
- **ADR-001**: Arquitectura Core + Módulos Descargables.
- **ADR-016**: Estrategia de Carga Dinámica de Módulos.
- **ESPEC-007**: Sistema de Descarga de Módulos.
- **Next.js Documentation**: Dynamic Imports.
