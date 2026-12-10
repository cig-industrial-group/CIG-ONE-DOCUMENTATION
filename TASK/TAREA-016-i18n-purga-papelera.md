# 📝 TAREA-016: i18n ES/EN Completo + Job de Purga de Papelera

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Stack**: Next.js 16, React 19, TypeScript, `next-intl`.

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Internacionalización desde el Diseño**: Todo texto visible debe pasar por el sistema i18n.
2. **Limpieza Automática**: La papelera debe purgarse automáticamente después de 30 días.

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Hardcodear texto en componentes React (usar `useTranslations`).
- 🚫 Permitir que registros de papelera permanezcan >30 días sin purga.

## 🎯 MISIÓN
Implementar:
1. **i18n ES/EN**: Sistema de traducciones con `next-intl`.
2. **Job de Purga**: Cron job que purge registros de papelera >30 días.

## 📁 ARCHIVOS ESPERADOS
```text
/src/core/i18n
├── config.ts
├── messages/
│   ├── es.json
│   └── en.json
└── middleware.ts

/src/core/papelera
└── services/
    └── purga.service.ts

/scripts
└── purga-papelera.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA

**`i18n/config.ts`**:
```typescript
import { getRequestConfig } from 'next-intl';

export default getRequestConfig(async () => ({
  locales: ['es', 'en'],
  defaultLocale: 'es',
  messages: (await import(`./messages/${locale}.json`)).default,
}));
```

**`i18n/messages/es.json`** (Extracto):
```json
{
  "auth": {
    "login": {
      "title": "Iniciar Sesión",
      "email": "Correo Electrónico",
      "password": "Contraseña",
      "submit": "Entrar",
      "error": "Credenciales inválidas"
    }
  },
  "common": {
    "loading": "Cargando...",
    "error": "Error",
    "success": "Éxito"
  }
}
```

**`papelera/services/purga.service.ts`**:
```typescript
import { prisma } from '@/lib/prisma';
import { registrarEventoAuditoria } from '@/core/audit/services/audit-logger.service';

export class PurgaService {
  /**
   * Purge registros de papelera que han expirado (>30 días).
   */
  async purgarExpirados(): Promise<number> {
    const ahora = new Date();
    
    // Buscar registros expirados
    const expirados = await prisma.papelera.findMany({
      where: {
        estado: 'EN_PAPELERA',
        expiraEn: { lt: ahora },
      },
    });

    let purgados = 0;

    for (const registro of expirados) {
      // Marcar como purgado (no eliminar, solo actualizar estado)
      await prisma.papelera.update({
        where: { id: registro.id },
        data: {
          estado: 'PURGADO',
          purgadoEn: ahora,
          purgadoPor: 'SYSTEM',
          datos: null, // Eliminar snapshot de datos
        },
      });

      await registrarEventoAuditoria({
        tipo: 'PAPELERA_PURGADA',
        descripcion: `Registro de papelera ${registro.id} purgado automáticamente`,
        datos: JSON.stringify({ entidad: registro.entidad, entidadId: registro.entidadId }),
        ipOrigen: 'SYSTEM',
      });

      purgados++;
    }

    return purgados;
  }
}

export const purgaService = new PurgaService();
```

**`scripts/purga-papelera.ts`**:
```typescript
import { purgaService } from '@/core/papelera/services/purga.service';

async function main() {
  console.log('🧹 Iniciando purga de papelera...');
  
  const purgados = await purgaService.purgarExpirados();
  
  console.log(`✅ Purga completada. ${purgados} registros purgados.`);
}

main()
  .catch((e) => {
    console.error('❌ Error en purga:', e);
    process.exit(1);
  })
  .finally(async () => {
    process.exit(0);
  });
```

**Cron Job** (en `package.json`):
```json
{
  "scripts": {
    "purga:papelera": "bun run scripts/purga-papelera.ts"
  }
}
```

Configurar en el servidor (ej: crontab):
```bash
# Ejecutar purga diariamente a las 3 AM
0 3 * * * cd /path/to/cig-one && bun run purga:papelera
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ El sistema i18n soporta ES y EN con `next-intl`.
2. ✅ Todos los textos visibles usan traducciones (no hardcodeados).
3. ✅ El job de purga elimina registros de papelera >30 días.
4. ✅ Cada purga se registra en `EventoAuditoria` con tipo `PAPELERA_PURGADA`.

## 📚 REFERENCIAS NORMATIVAS
- **ADR-014**: Internacionalización Bilingüe (ES/EN).
- **ADR-010**: Papelera de Tres Niveles.
- **ISO 9001:2015 §7.5**: Control de registros.

## 🔧 DEPENDENCIAS TÉCNICAS
```json
{
  "dependencies": {
    "next-intl": "3.5.0"
  }
}
```
