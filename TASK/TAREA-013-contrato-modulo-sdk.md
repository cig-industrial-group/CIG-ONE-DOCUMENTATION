# 📝 TAREA-013: Contrato de Módulo y SDK (`@cig-one/module-sdk`)

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Visión**: Ecosistema empresarial modular donde cada módulo debe integrarse con el Core mediante un contrato estandarizado.
- **Stack**: Next.js 16, TypeScript, Prisma, Bun (como workspace).

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Inversión de Dependencias**: Los módulos dependen del SDK del Core, no al revés. El Core no conoce la implementación interna de los módulos.
2. **Contrato Explícito**: Todo módulo debe implementar una interfaz `IModule` que define cómo se integra con el Core.
3. **Contexto de Seguridad**: Los módulos reciben el contexto del usuario autenticado (ID, permisos, rol) desde el Core, nunca lo obtienen por sí mismos.
4. **Extensibilidad sin Modificación**: Los módulos pueden registrar rutas, permisos, traducciones y migraciones sin modificar el código del Core (OCP - Open/Closed Principle).

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Permitir que un módulo acceda directamente a la BD del Core (solo vía SDK).
- 🚫 Permitir que un módulo valide permisos por su cuenta (debe usar el contexto del Core).
- 🚫 Permitir que un módulo registre auditoría sin pasar por el SDK del Core.
- 🚫 Permitir que un módulo emita folios sin usar el servicio del Core vía SDK.
- 🚫 Hardcodear rutas de módulos en el Core (deben registrarse dinámicamente vía manifiesto).

## 🎯 MISIÓN
Crear un paquete npm `@cig-one/module-sdk` que exponga:
1. **Interfaz `IModule`**: Contrato que todo módulo debe implementar.
2. **Contexto de Seguridad**: Tipo `ModuleContext` con usuario, permisos y rol.
3. **Clientes de Servicios**: Wrappers tipados para auditoría, folios, BD del módulo.
4. **Registro Dinámico**: Mecanismo para que los módulos registren rutas, permisos y traducciones.

## 📁 ARCHIVOS ESPERADOS
```text
/packages/module-sdk
├── package.json
├── tsconfig.json
├── src/
│   ├── index.ts                    # Exportaciones públicas
│   ├── types/
│   │   ├── module.interface.ts     # Interfaz IModule
│   │   ├── context.types.ts        # ModuleContext
│   │   └── manifest.types.ts       # Manifiesto extendido
│   ├── clients/
│   │   ├── audit.client.ts         # Cliente de auditoría
│   │   ├── folio.client.ts         # Cliente de folios
│   │   ├── db.client.ts            # Cliente de BD del módulo
│   │   └── i18n.client.ts          # Cliente de traducciones
│   └── registry/
│       ├── route.registry.ts       # Registro de rutas
│       └── permission.registry.ts  # Registro de permisos
└── README.md
```

## 📋 IMPLEMENTACIÓN DETALLADA (Contratos)

**`types/module.interface.ts`**:
```typescript
import { ModuleContext } from './context.types';
import { ModuleManifest } from './manifest.types';

/**
 * Interfaz que todo módulo de CIG ONE debe implementar.
 * El Core invoca estos métodos durante el ciclo de vida del módulo.
 */
export interface IModule {
  /**
   * Metadatos del módulo (se carga desde manifiesto.json)
   */
  manifest: ModuleManifest;

  /**
   * Se invoca cuando el módulo se carga por primera vez.
   * El módulo debe registrar sus rutas, permisos y traducciones aquí.
   */
  onLoad(context: ModuleContext): Promise<void>;

  /**
   * Se invoca cuando el módulo se desactiva o desinstala.
   * El módulo debe limpiar recursos (caches, listeners, etc.).
   */
  onUnload(): Promise<void>;

  /**
   * Punto de entrada de la UI del módulo.
   * Retorna un componente React que se renderiza en el layout del Core.
   */
  getUIComponent(): React.ComponentType;
}
```

**`types/context.types.ts`**:
```typescript
/**
 * Contexto de seguridad que el Core inyecta en cada módulo.
 * Los módulos NUNCA deben obtener esta información por sí mismos.
 */
export interface ModuleContext {
  /**
   * ID del usuario autenticado
   */
  usuarioId: string;

  /**
   * Nombre del usuario (snapshot)
   */
  usuarioNombre: string;

  /**
   * Clave del rol del usuario (ej: "ADMIN_SISTEMA", "OPERADOR_ALMACEN")
   */
  rolClave: string;

  /**
   * Permisos del usuario (array de strings, ej: ["manufacturing.almacen.ver"])
   */
  permisos: string[];

  /**
   * IP de origen del request
   */
  ipOrigen: string;

  /**
   * Clave del módulo actual (ej: "manufacturing")
   */
  moduloClave: string;

  /**
   * Verifica si el usuario tiene un permiso específico.
   * Los módulos DEBEN usar este método en lugar de validar por su cuenta.
   */
  tienePermiso(permiso: string): boolean;
}
```

**`types/manifest.types.ts`**:
```typescript
/**
 * Manifiesto extendido que incluye información de registro.
 * Este es el manifiesto.json del módulo + metadatos de registro.
 */
export interface ModuleManifest {
  clave: string;
  nombre: string;
  version: string;
  descripcion: string;
  autor: string;
  coreMinimo: string;
  dependencias: string[];
  permisos: string[]; // Permisos que introduce el módulo
  rutas: string[]; // Rutas que expone el módulo
  firma: string; // JWT firmado (ya validado por el Core)
  
  // Campos adicionales para registro dinámico
  traducciones?: {
    es: Record<string, string>;
    en: Record<string, string>;
  };
  migraciones?: string[]; // Rutas a archivos de migración SQL
}
```

**`clients/audit.client.ts`**:
```typescript
import { ModuleContext } from '../types/context.types';

/**
 * Cliente de auditoría que los módulos usan para registrar eventos.
 * Internamente delega al servicio de auditoría del Core.
 */
export class AuditClient {
  constructor(private context: ModuleContext) {}

  /**
   * Registra un evento de auditoría.
   * El usuarioId y usuarioNombre se inyectan automáticamente desde el contexto.
   */
  async registrarEvento(
    tipo: string,
    descripcion: string,
    datos?: Record<string, any>
  ): Promise<void> {
    // Delegar al servicio de auditoría del Core
    // En producción, esto haría una llamada interna a registrarEventoAuditoria
    const { registrarEventoAuditoria } = await import('@/core/audit/services/audit-logger.service');
    
    await registrarEventoAuditoria({
      tipo,
      descripcion,
      datos: datos ? JSON.stringify(datos) : undefined,
      usuarioId: this.context.usuarioId,
      usuarioNombre: this.context.usuarioNombre,
      ipOrigen: this.context.ipOrigen,
    });
  }
}
```

**`clients/folio.client.ts`**:
```typescript
import { ModuleContext } from '../types/context.types';

/**
 * Cliente de folios que los módulos usan para emitir folios monotónicos.
 * Internamente delega al servicio de folios del Core.
 */
export class FolioClient {
  constructor(private context: ModuleContext) {}

  /**
   * Emite un folio monotónico para una serie dada.
   * La clave de la serie debe incluir el prefijo del módulo (ej: "MAN-OC-20261209").
   */
  async emitirFolio(claveSerie: string): Promise<string> {
    const { folioService } = await import('@/core/database/services/folio.service');
    
    // Asegurar que la serie existe
    await folioService.crearSiNoExiste(claveSerie);
    
    // Emitir folio
    return folioService.emitirFolio(
      claveSerie,
      this.context.usuarioId,
      this.context.ipOrigen
    );
  }
}
```

**`clients/db.client.ts`**:
```typescript
import { PrismaClient } from '@prisma/client';

/**
 * Cliente de BD que los módulos usan para acceder a su propia base de datos.
 * Cada módulo tiene su propio esquema de Prisma en su directorio.
 */
export class DbClient {
  private prisma: PrismaClient;

  constructor(moduloClave: string) {
    // Cada módulo tiene su propia instancia de Prisma conectada a su esquema
    // La URL de conexión se construye dinámicamente basado en la clave del módulo
    const databaseUrl = process.env[`DATABASE_URL_${moduloClave.toUpperCase()}`] || 
                        process.env.DATABASE_URL;
    
    this.prisma = new PrismaClient({
      datasources: {
        db: {
          url: databaseUrl,
        },
      },
    });
  }

  /**
   * Retorna el cliente de Prisma del módulo.
   * Los módulos usan esto para hacer queries a sus propias tablas.
   */
  get client(): PrismaClient {
    return this.prisma;
  }

  /**
   * Cierra la conexión a la BD (se invoca en onUnload).
   */
  async disconnect(): Promise<void> {
    await this.prisma.$disconnect();
  }
}
```

**`registry/route.registry.ts`**:
```typescript
import { ModuleManifest } from '../types/manifest.types';

/**
 * Registro global de rutas de módulos.
 * El Core consulta este registro para construir el router dinámico.
 */
class RouteRegistry {
  private routes: Map<string, { moduloClave: string; ruta: string }> = new Map();

  /**
   * Registra las rutas de un módulo basado en su manifiesto.
   */
  registerRoutes(manifest: ModuleManifest): void {
    manifest.rutas.forEach((ruta) => {
      const key = `${manifest.clave}:${ruta}`;
      this.routes.set(key, {
        moduloClave: manifest.clave,
        ruta,
      });
    });
  }

  /**
   * Desregistra las rutas de un módulo (cuando se desinstala).
   */
  unregisterRoutes(moduloClave: string): void {
    for (const [key, value] of this.routes.entries()) {
      if (value.moduloClave === moduloClave) {
        this.routes.delete(key);
      }
    }
  }

  /**
   * Retorna todas las rutas registradas.
   */
  getAllRoutes(): Array<{ moduloClave: string; ruta: string }> {
    return Array.from(this.routes.values());
  }

  /**
   * Retorna las rutas de un módulo específico.
   */
  getRoutesByModule(moduloClave: string): string[] {
    return Array.from(this.routes.values())
      .filter((r) => r.moduloClave === moduloClave)
      .map((r) => r.ruta);
  }
}

export const routeRegistry = new RouteRegistry();
```

**`index.ts`** (Exportaciones públicas):
```typescript
// Tipos
export type { IModule } from './types/module.interface';
export type { ModuleContext } from './types/context.types';
export type { ModuleManifest } from './types/manifest.types';

// Clientes
export { AuditClient } from './clients/audit.client';
export { FolioClient } from './clients/folio.client';
export { DbClient } from './clients/db.client';

// Registros
export { routeRegistry } from './registry/route.registry';
```

**`package.json`**:
```json
{
  "name": "@cig-one/module-sdk",
  "version": "1.0.0",
  "description": "SDK para desarrollo de módulos de CIG ONE",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc",
    "dev": "tsc --watch"
  },
  "dependencies": {
    "@prisma/client": "5.9.1"
  },
  "devDependencies": {
    "typescript": "5.3.3",
    "@types/node": "20.11.16",
    "@types/react": "19.0.0"
  },
  "peerDependencies": {
    "react": "19.0.0"
  }
}
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ El paquete `@cig-one/module-sdk` se compila sin errores con `bun run build`.
2. ✅ La interfaz `IModule` define los métodos `onLoad`, `onUnload` y `getUIComponent`.
3. ✅ El tipo `ModuleContext` incluye `usuarioId`, `usuarioNombre`, `rolClave`, `permisos`, `ipOrigen`, `moduloClave` y el método `tienePermiso`.
4. ✅ Los clientes `AuditClient`, `FolioClient` y `DbClient` delegan correctamente a los servicios del Core.
5. ✅ El `routeRegistry` permite registrar y desregistrar rutas dinámicamente.
6. ✅ El `package.json` expone correctamente las exportaciones públicas en `dist/index.js` y `dist/index.d.ts`.

## 📚 REFERENCIAS NORMATIVAS
- **ADR-001**: Arquitectura Core + Módulos Descargables.
- **ESPEC-007**: Sistema de Descarga de Módulos.
- **Principio SOLID - DIP**: Dependency Inversion Principle.
- **Principio SOLID - OCP**: Open/Closed Principle.

## 🔧 DEPENDENCIAS TÉCNICAS
```json
{
  "dependencies": {
    "@prisma/client": "5.9.1"
  },
  "devDependencies": {
    "typescript": "5.3.3"
  }
}
```
