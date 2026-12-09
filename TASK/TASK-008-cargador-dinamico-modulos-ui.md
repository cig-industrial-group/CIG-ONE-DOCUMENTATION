# 📝 TAREA-008: Cargador Dinámico de Módulos en UI

## 🎯 CONTEXTO DEL PROYECTO

**Nombre**: CIG ONE  
**Visión**: Ecosistema empresarial modular para manufactura industrial con arquitectura Core + Módulos Descargables  
**Modelo**: Licenciamiento por módulos (perpetuo/suscripción) con validación online + grace period 72h  
**Arquitectura**: Core (cascarón base) + Módulos independientes descargables desde GitHub Releases  
**Stack Tecnológico**:
- Framework: Next.js 16 (App Router)
- UI: React 19
- Lenguaje: TypeScript (modo estricto)
- CSS: Tailwind CSS 4
- Componentes UI: shadcn/ui (latest)
- Estado: React Query (latest)
- Runtime: Bun (latest)

## 🛡️ PRINCIPIOS FUNDAMENTALES

1. **Aislamiento Total**: Un error en un módulo NO debe colgar el Core
2. **Carga Dinámica**: El Core no importa estáticamente ningún código de los módulos
3. **SOLID - DIP**: El Core depende de abstracciones, no de implementaciones de módulos
4. **Resiliencia**: Error Boundaries capturan errores de módulos sin afectar la UI principal

## 🚫 PROHIBICIONES ABSOLUTAS

- Importar estáticamente código de módulos en el Core
- Permitir que un error de módulo propague al Core sin captura
- Hardcodear rutas de módulos en el Core
- Mezclar lógica de módulos con lógica del Core
- Cargar módulos que no estén en la lista de activos
- Omitir validación de permisos antes de cargar un módulo

## 🎯 MISIÓN

Implementar el cargador dinámico de módulos en la UI, permitiendo que el Core renderice componentes de módulos sin importarlos estáticamente. Usar Error Boundaries para aislar fallos de módulos y React Query para gestionar el estado de módulos activos.

## 📁 ARCHIVOS ESPERADOS

```
/src/core/ui
├── components/
│   ├── ModuleLoader.tsx
│   ├── ModuleErrorBoundary.tsx
│   └── ModuleList.tsx
├── hooks/
│   └── useActiveModules.ts
└── services/
    └── module-registry.service.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA

### module-registry.service.ts

```typescript
import { prisma } from '@/lib/prisma';

export interface ActiveModule {
  name: string;
  version: string;
  entryPoint: string;
  permissions: string[];
}

export class ModuleRegistryService {
  async getActiveModules(): Promise<ActiveModule[]> {
    const installedModules = await prisma.installedModule.findMany({
      where: { isActive: true, deletedAt: null },
    });

    return installedModules.map((mod) => ({
      name: mod.moduleName,
      version: mod.version,
      entryPoint: `modulos-activos/${mod.moduleName}/index.js`,
      permissions: [], // Se cargan desde el manifiesto del módulo
    }));
  }
}
```

### useActiveModules.ts (React Query Hook)

```typescript
import { useQuery } from '@tanstack/react-query';
import { ModuleRegistryService, ActiveModule } from '../services/module-registry.service';

const moduleRegistryService = new ModuleRegistryService();

export function useActiveModules() {
  return useQuery<ActiveModule[]>({
    queryKey: ['active-modules'],
    queryFn: () => moduleRegistryService.getActiveModules(),
    staleTime: 5 * 60 * 1000, // 5 minutos
    retry: 2,
  });
}
```

### ModuleErrorBoundary.tsx

```typescript
import { Component, ReactNode, ErrorInfo } from 'react';

interface Props {
  moduleName: string;
  fallback: ReactNode;
  children: ReactNode;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

export class ModuleErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error(`Error en módulo ${this.props.moduleName}:`, error, errorInfo);
    
    // Aquí se podría integrar con un servicio de logging externo
    // registrarErrorModulo(this.props.moduleName, error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback;
    }

    return this.props.children;
  }
}
```

### ModuleLoader.tsx

```typescript
'use client';

import { lazy, Suspense, ComponentType } from 'react';
import { ModuleErrorBoundary } from './ModuleErrorBoundary';
import { Alert, AlertDescription, AlertTitle } from '@/components/ui/alert';
import { AlertCircle, Loader2 } from 'lucide-react';

interface ModuleLoaderProps {
  moduleName: string;
  entryPoint: string;
  fallback?: React.ReactNode;
  errorFallback?: React.ReactNode;
}

export function ModuleLoader({
  moduleName,
  entryPoint,
  fallback,
  errorFallback,
}: ModuleLoaderProps) {
  // Carga dinámica del módulo
  const ModuleComponent = lazy(() =>
    import(/* @vite-ignore */ entryPoint).catch((error) => {
      console.error(`Error cargando módulo ${moduleName}:`, error);
      throw error;
    })
  );

  const defaultFallback = (
    <div className="flex items-center justify-center p-8">
      <Loader2 className="h-8 w-8 animate-spin text-muted-foreground" />
      <span className="ml-2 text-muted-foreground">Cargando módulo...</span>
    </div>
  );

  const defaultErrorFallback = (
    <Alert variant="destructive">
      <AlertCircle className="h-4 w-4" />
      <AlertTitle>Error al cargar módulo</AlertTitle>
      <AlertDescription>
        El módulo "{moduleName}" no pudo ser cargado. Por favor, contacte al administrador.
      </AlertDescription>
    </Alert>
  );

  return (
    <ModuleErrorBoundary
      moduleName={moduleName}
      fallback={errorFallback || defaultErrorFallback}
    >
      <Suspense fallback={fallback || defaultFallback}>
        <ModuleComponent />
      </Suspense>
    </ModuleErrorBoundary>
  );
}
```

### ModuleList.tsx

```typescript
'use client';

import { useActiveModules } from '../hooks/useActiveModules';
import { ModuleLoader } from './ModuleLoader';
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import { Alert, AlertDescription, AlertTitle } from '@/components/ui/alert';
import { AlertCircle, Package } from 'lucide-react';

export function ModuleList() {
  const { data: modules, isLoading, error } = useActiveModules();

  if (isLoading) {
    return (
      <Card>
        <CardContent className="flex items-center justify-center p-8">
          <p className="text-muted-foreground">Cargando módulos activos...</p>
        </CardContent>
      </Card>
    );
  }

  if (error) {
    return (
      <Alert variant="destructive">
        <AlertCircle className="h-4 w-4" />
        <AlertTitle>Error</AlertTitle>
        <AlertDescription>
          No se pudieron cargar los módulos activos. Por favor, recargue la página.
        </AlertDescription>
      </Alert>
    );
  }

  if (!modules || modules.length === 0) {
    return (
      <Card>
        <CardContent className="flex flex-col items-center justify-center p-8">
          <Package className="h-12 w-12 text-muted-foreground mb-4" />
          <p className="text-muted-foreground">No hay módulos activos instalados</p>
        </CardContent>
      </Card>
    );
  }

  return (
    <div className="grid gap-4">
      {modules.map((module) => (
        <Card key={module.name}>
          <CardHeader>
            <CardTitle className="flex items-center gap-2">
              <Package className="h-5 w-5" />
              {module.name}
              <span className="text-sm font-normal text-muted-foreground">
                v{module.version}
              </span>
            </CardTitle>
          </CardHeader>
          <CardContent>
            <ModuleLoader
              moduleName={module.name}
              entryPoint={module.entryPoint}
            />
          </CardContent>
        </Card>
      ))}
    </div>
  );
}
```

## ✅ CRITERIOS DE ACEPTACIÓN

1. ✅ El Core no importa estáticamente ningún código de los módulos
2. ✅ La UI consulta qué módulos están activos y cargados vía React Query
3. ✅ Renderizado dinámico de puntos de entrada de módulos usando `lazy()`
4. ✅ Aislamiento total: Un error en un módulo no colga el Core (Error Boundary)
5. ✅ Fallbacks personalizados para estados de carga y error
6. ✅ TypeScript estricto: todos los tipos definidos
7. ✅ Caché de módulos activos con staleTime de 5 minutos
8. ✅ Manejo de estados: loading, error, empty, success
9. ✅ Componentes reutilizables y testeables
10. ✅ UI responsiva con shadcn/ui y Tailwind CSS 4

## 📚 REFERENCIAS NORMATIVAS

- **ADR-001**: Arquitectura Core + Módulos Descargables
- **ADR-008**: Cargador Dinámico de Módulos
- **Principio SOLID - DIP**: Dependency Inversion Principle
- **React Best Practices**: Lazy Loading, Error Boundaries, Suspense

## 🔧 DEPENDENCIAS TÉCNICAS

```json
{
  "dependencies": {
    "@tanstack/react-query": "^5.17.0",
    "lucide-react": "^0.303.0"
  }
}
```
