# 📝 TAREA-007: Sistema de Descarga de Módulos

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Stack**: Next.js 16, TypeScript, Node.js `crypto`, `tar`, `fs/promises`.

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Cadena de Confianza**: Doble verificación obligatoria: Hash SHA-256 del artefacto + Firma ECDSA P-256 del manifiesto.
2. **Aislamiento y Limpieza**: Cualquier fallo en la validación debe resultar en la eliminación inmediata de archivos temporales.
3. **Prevención de Zip Slip**: Validar estrictamente que las rutas extraídas no contengan secuencias `../` que permitan escritura fuera del directorio de módulos.

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Instalar un módulo si falla la validación del hash SHA-256 del `.tar.gz`.
- 🚫 Instalar un módulo si la firma del `manifiesto.json` es inválida.
- 🚫 Permitir path traversal (`../`) durante la extracción del tar.
- 🚫 Dejar archivos `.tar.gz` o directorios temporales en el sistema tras un fallo.

## 🎯 MISIÓN
Implementar el flujo de 5 pasos de ESPEC-007: Descargar, Validar Hash, Extraer, Validar Firma del Manifiesto, y Registrar en BD, con manejo robusto de errores y limpieza de recursos.

## 📁 ARCHIVOS ESPERADOS
```text
/src/core/modules
├── services/
│   └── module-installer.service.ts
├── utils/
│   ├── checksum.ts
│   └── signature.ts
└── types/
    └── module.types.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA (Contratos de ESPEC-007)

**`utils/checksum.ts`**:
```typescript
import { createHash } from 'crypto';
import { createReadStream } from 'fs';

export async function calcularSHA256(rutaArchivo: string): Promise<string> {
  return new Promise((resolve, reject) => {
    const hash = createHash('sha256');
    const stream = createReadStream(rutaArchivo);
    stream.on('data', (data) => hash.update(data));
    stream.on('end', () => resolve(`sha256:${hash.digest('hex')}`));
    stream.on('error', reject);
  });
}
```

**`services/module-installer.service.ts`**:
```typescript
import { writeFile, mkdir, rm, readFile } from 'fs/promises';
import { join, resolve } from 'path';
import { extract } from 'tar';
import { createHash, createVerify, createPublicKey } from 'crypto';
import { prisma } from '@/lib/prisma';
import { calcularSHA256 } from '../utils/checksum';
import { registrarEventoAuditoria } from '@/core/audit/services/audit-logger.service';

const CLAVE_PUBLICA_MODULOS = process.env.CLAVE_PUBLICA_MODULOS || '';
const DIRECTORIO_MODULOS = resolve(process.cwd(), 'modulos-activos');

export class ModuleInstallerService {
  async instalarModulo(urlDescarga: string, hashEsperado: string, token: string): Promise<void> {
    const tempDir = join(process.cwd(), 'tmp', `mod-${Date.now()}`);
    const tarPath = join(tempDir, 'module.tar.gz');

    try {
      await mkdir(tempDir, { recursive: true });

      // PASO 1: Descargar Paquete
      const response = await fetch(urlDescarga, { headers: { Authorization: `token ${token}` } });
      if (!response.ok) throw new Error(`DESCARGA_FALLIDA_${response.status}`);
      
      const buffer = await response.arrayBuffer();
      await writeFile(tarPath, Buffer.from(buffer));

      // PASO 2: Validar Integridad (SHA-256)
      const hashCalculado = await calcularSHA256(tarPath);
      if (hashCalculado !== hashEsperado) {
        throw new Error('HASH_INVALIDO: El checksum del paquete no coincide');
      }

      // PASO 3: Extraer Paquete (con protección Zip Slip)
      await mkdir(DIRECTORIO_MODULOS, { recursive: true });
      
      // 'tar' library en Node.js no previene zip slip por defecto, debemos filtrar
      await extract({
        file: tarPath,
        cwd: tempDir,
        filter: (path) => {
          const resolved = resolve(tempDir, path);
          if (!resolved.startsWith(tempDir)) {
            throw new Error(`ZIP_SLIP_DETECTED: Ruta insegura ${path}`);
          }
          return true;
        }
      });

      // PASO 4: Validar Firma del Manifiesto
      const manifiestoPath = join(tempDir, 'manifiesto.json');
      const manifiestoRaw = await readFile(manifiestoPath, 'utf-8');
      const manifiesto = JSON.parse(manifiestoRaw);

      // Calcular hash del manifiesto SIN la clave 'firma'
      const { firma, ...manifiestoSinFirma } = manifiesto;
      const manifiestoHash = `sha256:${createHash('sha256').update(JSON.stringify(manifiestoSinFirma)).digest('hex')}`;

      // Verificar que el JWT contiene este hash y está firmado
      const [header, payload, signature] = (firma as string).split('.');
      const payloadDecodificado = JSON.parse(Buffer.from(payload, 'base64').toString('utf-8'));
      
      if (payloadDecodificado.manifiestoHash !== manifiestoHash) {
        throw new Error('FIRMA_INVALIDA: El hash del manifiesto no coincide con el payload del JWT');
      }

      const verify = createVerify('SHA256');
      verify.update(`${header}.${payload}`);
      verify.end();
      const publicKey = createPublicKey(CLAVE_PUBLICA_MODULOS);
      
      if (!verify.verify(publicKey, Buffer.from(signature, 'base64'))) {
        throw new Error('FIRMA_INVALIDA: La firma criptográfica del manifiesto no es válida');
      }

      // PASO 5: Mover a directorio final y Registrar en BD
      const rutaFinal = join(DIRECTORIO_MODULOS, manifiesto.clave);
      await rm(rutaFinal, { recursive: true, force: true }); // Limpieza previa si existe
      await mkdir(rutaFinal, { recursive: true });
      
      // Mover contenido extraído (simplificado: copiar directorio)
      const { cp } = await import('fs/promises');
      await cp(tempDir, rutaFinal, { recursive: true });

      await prisma.moduloInstalado.upsert({
        where: { clave: manifiesto.clave },
        update: {
          version: manifiesto.version,
          rutaInstalacion: rutaFinal,
          hashIntegridad: hashCalculado,
          firmaValida: true,
          activo: true,
          actualizadoEn: new Date(),
        },
        create: {
          clave: manifiesto.clave,
          nombre: manifiesto.nombre,
          version: manifiesto.version,
          rutaInstalacion: rutaFinal,
          hashIntegridad: hashCalculado,
          firmaValida: true,
          activo: true,
        },
      });

      await registrarEventoAuditoria({
        tipo: 'MODULO_INSTALADO',
        descripcion: `Módulo ${manifiesto.clave} v${manifiesto.version} instalado exitosamente`,
        ipOrigen: 'SYSTEM',
      });

    } catch (error) {
      await registrarEventoAuditoria({
        tipo: 'MODULO_INSTALACION_FALLIDA',
        descripcion: `Fallo al instalar módulo`,
        datos: JSON.stringify({ error: (error as Error).message }),
        ipOrigen: 'SYSTEM',
      });
      throw error; // Propagar para que el controlador API maneje la respuesta
    } finally {
      // LIMPIEZA GARANTIZADA
      await rm(tempDir, { recursive: true, force: true }).catch(() => {});
    }
  }
}

export const moduleInstallerService = new ModuleInstallerService();
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ Si el hash calculado del `.tar.gz` no coincide con `hashEsperado`, lanza `Error('HASH_INVALIDO')` y limpia el directorio temporal.
2. ✅ El filtro de `extract` lanza `ZIP_SLIP_DETECTED` si intenta extraer un archivo con `../` fuera de `tempDir`.
3. ✅ La validación de firma calcula el hash del `manifiesto` excluyendo la clave `firma` y lo compara con `manifiestoHash` dentro del payload del JWT.
4. ✅ Solo tras superar todas las validaciones, se registra el módulo en `ModuloInstalado` con `firmaValida: true`.

## 📚 REFERENCIAS NORMATIVAS
- **ADR-001**: Arquitectura Core + Módulos Descargables.
- **ESPEC-007**: Sistema de Descarga de Módulos (Flujo de 5 pasos).
- **OWASP ASVS 5.3**: Protección de la cadena de suministro de software.

## 🔧 DEPENDENCIAS TÉCNICAS
```json
{
  "dependencies": {
    "tar": "6.2.0"
  }
}
```
