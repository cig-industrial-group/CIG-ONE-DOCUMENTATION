# 📝 TAREA-008: Cargador Dinámico de Módulos en UI y Registro

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Stack**: Next.js 16 (App Router), React 19, TypeScript.

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Aislamiento de Fallos**: Un error de renderizado en un módulo no debe colgar el Core (uso obligatorio de Error Boundaries).
2. **Desacoplamiento**: El Core no importa estáticamente el código de los módulos. Descubre qué módulos están activos vía API.
3. **Compatibilidad con Bundler**: Next.js requiere que las rutas de `import()` sean analizables estáticamente en tiempo de build. No se pueden usar variables completamente arbitrarias en `import()`.

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Importar directamente un módulo desde `src/modulos/...` en el código del Core.
- 🚫 Omitir el `ErrorBoundary` al renderizar un componente de módulo.
- 🚫 Exponer rutas de módulos que no estén marcados como `activo: true` en la BD.
- 🚫 Usar `eval()` o inyección de scripts para cargar módulos.

## 🎯 MISIÓN
Implementar un registro de módulos en el backend que exponga los módulos activos, y un componente `ModuleLoader` en el frontend que utilice `next/dynamic` con un patrón de ruta predecible (para satisfacer al bundler de Next.js) envuelto en un `ErrorBoundary` de React.

## 📁 ARCHIVOS ESPERADOS
```text
/src/core/modules
├── api/
│   └── activos/
│       └── route.ts
└── ui/
    ├── ModuleLoader.tsx
    └── ModuleErrorBoundary.tsx
```

## 📋 IMPLEMENTACIÓN DETALLADA (Contratos de ADR-001 / ESPEC-007)

**`api/activos/route.ts`**:
```typescript
import { NextResponse } from 'next/server';
import { prisma } from '@/lib/prisma';
import { requerirPermiso } from '@/core/auth/middleware/requerirPermiso';

export const GET = requerirPermiso('core.modulos.ver', async () => {
  const modulos = await prisma.moduloInstalado.findMany({
    where: { activo: true },
    select: { clave: true, nombre: true, version: true },
  });

  // El frontend usará la 'clave' para construir la ruta de importación dinámica
  // Asumimos que los módulos instalados siguen una convención de nombres en el proyecto 
  // o son servidos a través de un mecanismo de micro-frontend acordado.
  // Para cumplimiento estricto de Next.js, la ruta debe ser predecible.
  return NextResponse.json(modulos);
});
```

**`ui/ModuleErrorBoundary.tsx`**:
```typescript
'use client';

import { Component, ErrorInfo, ReactNode } from 'react';

interface Props {
  moduleName: string;
  children: ReactNode;
}

interface State {
  hasError: boolean;
}

export class ModuleErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(): State {
    return { hasError: true };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error(`[MODULE ERROR] Fallo en el módulo ${this.props.moduleName}:`, error, errorInfo);
    // Aquí se podría llamar a una API de auditoría para registrar el fallo de UI
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="p-4 border border-red-500 bg-red-50 rounded-md">
          <h3 className="text-red-800 font-semibold">Error en el Módulo</h3>
          <p className="text-red-600 text-sm">
            El módulo "{this.props.moduleName}" encontró un error y no pudo renderizarse. 
            El sistema Core permanece operativo.
          </p>
        </div>
      );
    }
    return this.props.children;
  }
}
```

**`ui/ModuleLoader.tsx`**:
```typescript
'use client';

import dynamic from 'next/dynamic';
import { ModuleErrorBoundary } from './ModuleErrorBoundary';
import { useEffect, useState } from 'react';

interface ModuleLoaderProps {
  moduleKey: string; // ej: 'manufacturing'
  fallback?: React.ReactNode;
}

// NOTA ARQUITECTÓNICA PARA NEXT.JS:
// Next.js necesita analizar estáticamente los imports dinámicos. 
// No podemos hacer import(`@/modulos/${moduleKey}`). 
// La solución es tener un registro centralizado de módulos soportados,
// o que los módulos se instalen como paquetes npm enlazados (workspace) 
// y se importen mediante un mapa predefinido que el Core conoce.

const MODULE_REGISTRY: Record<string, any> = {
  // Este mapa se actualiza cuando se añade soporte a un nuevo módulo en el Core,
  // o se utiliza un script de build que genera este archivo basado en 'modulos-activos'.
  // Por ahora, definimos la estructura de carga segura.
  manufacturing: dynamic(() => import('@/modulos/manufacturing/index').catch(() => null)),
  iqc: dynamic(() => import('@/modulos/iqc/index').catch(() => null)),
  // Los módulos no listados aquí no se cargarán, protegiendo al Core de código no auditado.
};

export function ModuleLoader({ moduleKey, fallback }: ModuleLoaderProps) {
  const [isSupported, setIsSupported] = useState(false);

  useEffect(() => {
    setIsSupported(!!MODULE_REGISTRY[moduleKey]);
  }, [moduleKey]);

  if (!isSupported) {
    return (
      <div className="p-4 text-muted-foreground">
        El módulo "{moduleKey}" no está registrado en el Core o no es compatible con esta versión.
      </div>
    );
  }

  const DynamicModule = MODULE_REGISTRY[moduleKey];

  return (
    <ModuleErrorBoundary moduleName={moduleKey}>
      <DynamicModule />
    </ModuleErrorBoundary>
  );
}
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ El endpoint `/api/modulos/activos` retorna solo módulos con `activo: true` y requiere el permiso `core.modulos.ver`.
2. ✅ El componente `ModuleLoader` utiliza `next/dynamic` para la carga diferida, satisfaciendo las necesidades del bundler de Next.js.
3. ✅ Si el componente del módulo lanza un error de renderizado, `ModuleErrorBoundary` lo captura, muestra un mensaje de fallback amigable y **no** propaga el error al árbol de React del Core.
4. ✅ Si se solicita un `moduleKey` que no existe en el `MODULE_REGISTRY`, se muestra un mensaje de "no soportado" en lugar de intentar un import dinámico arbitrario (prevención de ejecución de código no auditado).

## 📚 REFERENCIAS NORMATIVAS
- **ADR-001**: Cargador dinámico de módulos y aislamiento de fallos.
- **ESPEC-007**: Estructura de paquetes y registro.
- **Next.js Documentation**: Dynamic Imports and Code Splitting.

## 🔧 DEPENDENCIAS TÉCNICAS
```json
{
  "dependencies": {
    "react": "19.0.0",
    "next": "16.0.0"
  }
}
```
