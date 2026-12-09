# 📝 TAREA-010: Sistema de Auditoría (Ledger Inmutable)

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Stack**: Next.js 16, TypeScript, Prisma, PostgreSQL 16+.

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Inmutabilidad**: Los registros de auditoría NUNCA se modifican ni eliminan. Solo se insertan.
2. **Referencias Suaves + Snapshots**: Los campos `usuarioId` y `usuarioNombre` son snapshots, no FKs. Si el usuario se elimina, el registro de auditoría sobrevive con el nombre capturado en el momento del evento.
3. **Trazabilidad Completa**: Todo evento crítico del sistema (auth, licencias, módulos, permisos) debe registrar su ocurrencia.

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Ejecutar `UPDATE` o `DELETE` en la tabla `EventoAuditoria` desde la aplicación.
- 🚫 Usar Foreign Keys (`@relation`) en `EventoAuditoria` hacia `Usuario`.
- 🚫 Omitir el registro de auditoría en operaciones críticas (login, cambio de permisos, instalación de módulos).
- 🚫 Almacenar datos sensibles (contraseñas, tokens) en el campo `datos`.

## 🎯 MISIÓN
Implementar el servicio `registrarEventoAuditoria` que inserte registros en `EventoAuditoria` con referencias suaves y snapshots, y garantizar que la tabla sea append-only a nivel de aplicación.

## 📁 ARCHIVOS ESPERADOS
```text
/src/core/audit
├── services/
│   └── audit-logger.service.ts
└── types/
    └── audit.types.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA (Contratos de ADR-012 / ESPEC-001)

**`types/audit.types.ts`**:
```typescript
export type TipoEventoAuditoria =
  // Autenticación
  | 'LOGIN_EXITOSO'
  | 'LOGIN_FALLIDO'
  | 'LOGOUT'
  | 'SESSION_REVOCADA'
  | 'PASSWORD_CAMBIADO'
  | 'SETUP_COMPLETADO'
  // Autorización
  | 'PERMISO_CONCEDIDO'
  | 'PERMISO_DENEGADO'
  // Licencias
  | 'LICENCIA_VALIDADA_EXITO'
  | 'LICENCIA_EN_GRACE_PERIOD'
  | 'LICENCIA_VALIDACION_FALLIDA'
  // Módulos
  | 'MODULO_INSTALADO'
  | 'MODULO_INSTALACION_FALLIDA'
  | 'MODULO_ACTUALIZADO'
  | 'MODULO_DESINSTALADO'
  // Bootstrap
  | 'BOOTSTRAP_FETCH_FALLIDO'
  | 'BOOTSTRAP_FIRMA_INVALIDA'
  | 'BOOTSTRAP_CONFIG_EXPIRADA'
  // Usuarios
  | 'USUARIO_CREADO'
  | 'USUARIO_MODIFICADO'
  | 'USUARIO_DESACTIVADO'
  | 'USUARIO_ACTIVADO'
  | 'USUARIO_ELIMINADO'
  // Roles
  | 'ROL_CREADO'
  | 'ROL_MODIFICADO'
  | 'ROL_ELIMINADO'
  // Genéricos
  | 'DATO_CREADO'
  | 'DATO_MODIFICADO'
  | 'DATO_ELIMINADO'
  | 'DATO_RESTAURADO';

export interface EventoAuditoriaInput {
  tipo: TipoEventoAuditoria;
  descripcion: string;
  datos?: Record<string, any>; // Se stringifica a JSON
  usuarioId?: string; // Referencia suave (sin FK)
  usuarioNombre?: string; // Snapshot del nombre
  ipOrigen?: string;
}
```

**`services/audit-logger.service.ts`**:
```typescript
import { prisma } from '@/lib/prisma';
import { EventoAuditoriaInput } from '../types/audit.types';

export async function registrarEventoAuditoria(input: EventoAuditoriaInput): Promise<void> {
  try {
    await prisma.eventoAuditoria.create({
      data: {
        tipo: input.tipo,
        descripcion: input.descripcion,
        datos: input.datos ? JSON.stringify(input.datos) : null,
        usuarioId: input.usuarioId, // Referencia suave (String, no FK)
        usuarioNombre: input.usuarioNombre, // Snapshot
        ipOrigen: input.ipOrigen,
      },
    });
  } catch (error) {
    // CRÍTICO: Si falla la auditoría, registrar en consola pero NO bloquear la operación principal.
    // Esto es una excepción controlada al principio de Fail-Fast, porque la auditoría no debe
    // impedir operaciones de negocio, pero debe ser monitoreada.
    console.error('[AUDIT LOGGER ERROR] Fallo al registrar evento de auditoría:', error);
    
    // En producción, enviar a un sistema de monitoreo externo (ej: Sentry, DataDog)
    // await externalMonitoringService.captureException(error);
  }
}

// Helper para obtener el nombre del usuario si no se proporciona
export async function obtenerSnapshotUsuario(usuarioId: string): Promise<string | undefined> {
  try {
    const usuario = await prisma.usuario.findUnique({
      where: { id: usuarioId },
      select: { nombre: true },
    });
    return usuario?.nombre;
  } catch {
    return undefined;
  }
}
```

**Ejemplo de uso en un servicio de negocio**:
```typescript
// En user.service.ts
import { registrarEventoAuditoria, obtenerSnapshotUsuario } from '@/core/audit/services/audit-logger.service';

export async function desactivarUsuario(usuarioId: string, operadorId: string, ipOrigen: string) {
  const usuarioNombre = await obtenerSnapshotUsuario(usuarioId);
  
  await prisma.usuario.update({
    where: { id: usuarioId },
    data: { activo: false },
  });

  await registrarEventoAuditoria({
    tipo: 'USUARIO_DESACTIVADO',
    descripcion: `Usuario ${usuarioId} fue desactivado`,
    usuarioId: operadorId,
    usuarioNombre: await obtenerSnapshotUsuario(operadorId),
    datos: { usuarioDesactivadoId: usuarioId, usuarioDesactivadoNombre: usuarioNombre },
    ipOrigen,
  });
}
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ La función `registrarEventoAuditoria` inserta un registro en `EventoAuditoria` con todos los campos proporcionados.
2. ✅ El campo `usuarioId` es un `String` sin `@relation` (referencia suave), permitiendo que el registro sobreviva si el usuario se elimina.
3. ✅ El campo `usuarioNombre` almacena el snapshot del nombre en el momento del evento.
4. ✅ Si la inserción falla, se registra el error en consola pero NO se lanza una excepción que bloquee la operación principal.
5. ✅ El tipo `TipoEventoAuditoria` es un union type cerrado que cubre todos los eventos críticos del sistema.

## 📚 REFERENCIAS NORMATIVAS
- **ADR-012**: Ledger de Auditoría Inmutable.
- **ESPEC-001**: Modelo `EventoAuditoria` (campos `usuarioId`, `usuarioNombre` como referencias suaves).
- **NIST SP 800-53 AU-2**: Event Logging.
- **NIST SP 800-53 AU-9**: Protection of Audit Information.
- **ISO/IEC 27001 A.8.15**: Logging.

## 🔧 DEPENDENCIAS TÉCNICAS
```json
{
  "dependencies": {
    "@prisma/client": "5.9.1"
  }
}
```
