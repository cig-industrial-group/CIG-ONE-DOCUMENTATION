# 📝 TAREA-011: Folios Monotónicos y Transacciones con Reintentos

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Stack**: Next.js 16, TypeScript, Prisma, PostgreSQL 16+.

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Unicidad Garantizada**: Un folio emitido es único para siempre. Aunque el documento asociado se elimine, el número jamás se reutiliza (ADR-004).
2. **Atomicidad**: La emisión de folios debe ocurrir dentro de una transacción con aislamiento `SERIALIZABLE` para prevenir condiciones de carrera.
3. **Resiliencia**: Las transacciones deben reintentar automáticamente ante errores de serialización (40001) o deadlock (40P01).

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Emitir folios fuera de una transacción atómica.
- 🚫 Usar `read-then-write` (leer el último folio, incrementar en la aplicación, escribir). Esto causa condiciones de carrera.
- 🚫 Decrementar el campo `ultimo` en `SecuenciaFolio`. Solo se incrementa.
- 🚫 Usar `db.$transaction` directo. Siempre usar la función `transaccion()` con reintentos.
- 🚫 Reutilizar folios de documentos eliminados (aceptar "huecos" en la secuencia).

## 🎯 MISIÓN
Implementar la función `transaccion()` con reintentos exponenciales para errores de serialización/deadlock, y el servicio `emitirFolio()` que genere folios monotónicos de forma atómica usando `UPDATE ... RETURNING`.

## 📁 ARCHIVOS ESPERADOS
```text
/src/core/database
├── services/
│   ├── transaccion.service.ts
│   └── folio.service.ts
└── types/
    └── database.types.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA (Contratos de ADR-004)

**`services/transaccion.service.ts`**:
```typescript
import { prisma } from '@/lib/prisma';
import { Prisma } from '@prisma/client';

const MAX_REINTENTOS = 3;
const DELAY_BASE_MS = 100;

export async function transaccion<T>(
  fn: (tx: Prisma.TransactionClient) => Promise<T>,
  reintentos = 0
): Promise<T> {
  try {
    return await prisma.$transaction(async (tx) => {
      // Establecer aislamiento SERIALIZABLE para prevenir condiciones de carrera en folios
      await tx.$executeRaw`SET TRANSACTION ISOLATION LEVEL SERIALIZABLE`;
      return fn(tx);
    });
  } catch (error) {
    // Códigos de error de PostgreSQL para reintentar
    // 40001: serialization_failure
    // 40P01: deadlock_detected
    const esErrorReintentable = 
      error instanceof Prisma.PrismaClientKnownRequestError &&
      (error.code === '40001' || error.code === '40P01');

    if (esErrorReintentable && reintentos < MAX_REINTENTOS) {
      const delay = DELAY_BASE_MS * Math.pow(2, reintentos); // Backoff exponencial
      console.warn(`[TRANSACCION] Error ${error.code}. Reintentando en ${delay}ms (intento ${reintentos + 1}/${MAX_REINTENTOS})`);
      await new Promise(resolve => setTimeout(resolve, delay));
      return transaccion(fn, reintentos + 1);
    }

    throw error;
  }
}
```

**`services/folio.service.ts`**:
```typescript
import { transaccion } from './transaccion.service';
import { prisma } from '@/lib/prisma';
import { registrarEventoAuditoria } from '@/core/audit/services/audit-logger.service';

export class FolioService {
  /**
   * Emite un folio monotónico para una serie dada.
   * 
   * @param clave - Clave de la serie (ej: "SAL-20261204", "OC-20261204")
   * @param usuarioId - ID del usuario que solicita el folio (para auditoría)
   * @param ipOrigen - IP de origen (para auditoría)
   * @returns El folio completo formateado (ej: "SAL-20261204-0001")
   */
  async emitirFolio(clave: string, usuarioId?: string, ipOrigen?: string): Promise<string> {
    return transaccion(async (tx) => {
      // 1. Actualizar atómicamente y obtener el nuevo valor
      const resultado = await tx.$queryRaw<Array<{ ultimo: number }>>`
        UPDATE "SecuenciaFolio"
        SET ultimo = ultimo + 1, actualizadoEn = NOW()
        WHERE clave = ${clave}
        RETURNING ultimo
      `;

      if (resultado.length === 0) {
        throw new Error(`SERIE_NO_ENCONTRADA: La serie ${clave} no existe en SecuenciaFolio`);
      }

      const nuevoUltimo = resultado[0].ultimo;

      // 2. Formatear el folio (ej: "SAL-20261204-0001")
      const folio = `${clave}-${String(nuevoUltimo).padStart(4, '0')}`;

      // 3. Registrar en auditoría (fuera de la transacción de folio para no bloquear)
      // Nota: Esto se hace después de que la transacción principal commit
      setImmediate(async () => {
        await registrarEventoAuditoria({
          tipo: 'FOLIO_EMITIDO',
          descripcion: `Folio ${folio} emitido para la serie ${clave}`,
          usuarioId,
          ipOrigen,
          datos: { clave, folio, numero: nuevoUltimo },
        });
      });

      return folio;
    });
  }

  /**
   * Crea una nueva serie de folios si no existe.
   */
  async crearSiNoExiste(clave: string, valorInicial = 0): Promise<void> {
    await prisma.secuenciaFolio.upsert({
      where: { clave },
      update: {},
      create: { clave, ultimo: valorInicial },
    });
  }
}

export const folioService = new FolioService();
```

**Ejemplo de uso en un servicio de negocio**:
```typescript
// En un servicio de movimientos de almacén
import { folioService } from '@/core/database/services/folio.service';
import { transaccion } from '@/core/database/services/transaccion.service';

export async function crearMovimientoAlmacen(data: any, usuarioId: string, ipOrigen: string) {
  return transaccion(async (tx) => {
    // 1. Emitir folio atómicamente
    const claveSerie = `SAL-${new Date().toISOString().split('T')[0].replace(/-/g, '')}`;
    await folioService.crearSiNoExiste(claveSerie);
    const folio = await folioService.emitirFolio(claveSerie, usuarioId, ipOrigen);

    // 2. Crear el movimiento con el folio emitido
    const movimiento = await tx.movimientoAlmacen.create({
      data: {
        folio,
        ...data,
      },
    });

    return movimiento;
  });
}
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ La función `transaccion()` reintenta automáticamente hasta 3 veces ante errores `40001` (serialization_failure) o `40P01` (deadlock_detected) con backoff exponencial.
2. ✅ `emitirFolio()` ejecuta `UPDATE ... RETURNING` dentro de una transacción con aislamiento `SERIALIZABLE`, garantizando atomicidad.
3. ✅ Dos llamadas concurrentes a `emitirFolio()` con la misma `clave` retornan folios diferentes (no hay condición de carrera).
4. ✅ El campo `ultimo` en `SecuenciaFolio` solo se incrementa, nunca se decrementa.
5. ✅ Si la serie no existe, se lanza `Error('SERIE_NO_ENCONTRADA')` en lugar de crearla implícitamente.
6. ✅ Cada emisión de folio se registra en `EventoAuditoria` con tipo `FOLIO_EMITIDO`.

## 📚 REFERENCIAS NORMATIVAS
- **ADR-004**: Folios Monotónicos (Series No Reutilizables).
- **ESPEC-001**: Modelo `SecuenciaFolio`.
- **ISO 9001:2015 §7.5**: Control de documentos y registros (identificadores únicos).
- **NIST SP 800-53 AU-2**: Registro de eventos (cada emisión de folio queda auditada).

## 🔧 DEPENDENCIAS TÉCNICAS
```json
{
  "dependencies": {
    "@prisma/client": "5.9.1"
  }
}
```
