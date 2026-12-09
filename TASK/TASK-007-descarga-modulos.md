# 📝 TAREA-007: Sistema de Descarga de Módulos

## 🎯 CONTEXTO DEL PROYECTO

**Nombre**: CIG ONE  
**Visión**: Ecosistema empresarial modular para manufactura industrial con arquitectura Core + Módulos Descargables  
**Modelo**: Licenciamiento por módulos (perpetuo/suscripción) con validación online + grace period 72h  
**Arquitectura**: Core (cascarón base) + Módulos independientes descargables desde GitHub Releases  
**Stack Tecnológico**:
- Framework: Next.js 16 (App Router)
- UI: React 19
- Lenguaje: TypeScript (modo estricto)
- ORM: Prisma (latest)
- Base de Datos: PostgreSQL 16+
- Runtime: Bun (latest)

## 🛡️ PRINCIPIOS FUNDAMENTALES

1. **Fail-Fast**: Si la verificación de integridad falla, el módulo NO se instala
2. **Defensa en Profundidad**: Doble verificación (SHA-256 + firma ECDSA P-256)
3. **Supply Chain Security**: Solo módulos firmados por el proveedor oficial son aceptados
4. **Trazabilidad Absoluta**: Cada intento de descarga (éxito o fallo) se audita

## 🚫 PROHIBICIONES ABSOLUTAS

- Instalar módulos sin verificar hash SHA-256
- Instalar módulos sin verificar firma ECDSA P-256
- Descargar módulos desde fuentes no oficiales
- Permitir que un módulo sobrescriba archivos del Core
- Omitir registro de auditoría en descargas
- Mantener archivos temporales después de una descarga fallida

## 🎯 MISIÓN

Implementar el sistema de descarga segura de módulos desde GitHub Releases, con doble verificación de integridad (hash SHA-256 del artefacto + firma ECDSA P-256 del manifiesto). Si alguna verificación falla, el módulo se rechaza y se elimina cualquier archivo temporal.

## 📁 ARCHIVOS ESPERADOS

```
/src/core/modules
├── services/
│   ├── module-downloader.service.ts
│   ├── module-installer.service.ts
│   └── integrity-verifier.service.ts
├── types/
│   └── module.types.ts
└── utils/
    └── checksum-calculator.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA

### module.types.ts

```typescript
export interface ModuleManifest {
  name: string;
  version: string;
  description: string;
  author: string;
  entryPoint: string; // "index.js"
  permissions: string[]; // Permisos que requiere el módulo
  dependencies: string[]; // Otros módulos requeridos
}

export interface ModuleArtifact {
  name: string;
  version: string;
  downloadUrl: string;
  checksum: string; // SHA-256 esperado
  signature: string; // Firma ECDSA P-256 del manifiesto
  size: number;
}

export interface InstalledModule {
  id: string;
  name: string;
  version: string;
  installedAt: Date;
  isActive: boolean;
  checksum: string;
  signature: string;
}
```

### checksum-calculator.ts

```typescript
import { createHash } from 'crypto';
import { createReadStream } from 'fs';

export async function calculateSHA256(filePath: string): Promise<string> {
  return new Promise((resolve, reject) => {
    const hash = createHash('sha256');
    const stream = createReadStream(filePath);

    stream.on('data', (data) => hash.update(data));
    stream.on('end', () => resolve(hash.digest('hex')));
    stream.on('error', reject);
  });
}
```

### integrity-verifier.service.ts

```typescript
import { createVerify } from 'crypto';
import { BOOTSTRAP_PUBLIC_KEY } from '@/core/bootstrap/utils/public-key';

export class IntegrityVerifierService {
  async verifyChecksum(fileChecksum: string, expectedChecksum: string): Promise<boolean> {
    return fileChecksum.toLowerCase() === expectedChecksum.toLowerCase();
  }

  async verifySignature(manifest: string, signature: string): Promise<boolean> {
    const verifier = createVerify('SHA256');
    verifier.update(manifest);
    verifier.end();

    const signatureBuffer = Buffer.from(signature, 'base64');
    return verifier.verify(BOOTSTRAP_PUBLIC_KEY, signatureBuffer);
  }
}
```

### module-downloader.service.ts

```typescript
import { createWriteStream } from 'fs';
import { pipeline } from 'stream/promises';
import { tmpdir } from 'os';
import { join } from 'path';
import { ModuleArtifact } from '../types/module.types';
import { calculateSHA256 } from '../utils/checksum-calculator';
import { registrarEventoAuditoria } from '@/core/audit/services/audit-logger.service';

export class ModuleDownloaderService {
  async downloadModule(artifact: ModuleArtifact): Promise<string> {
    const tempPath = join(tmpdir(), `module-${artifact.name}-${Date.now()}.tar.gz`);

    try {
      // 1. Descargar artefacto
      const response = await fetch(artifact.downloadUrl);
      if (!response.ok) {
        throw new Error(`Descarga fallida: ${response.status}`);
      }

      const fileStream = createWriteStream(tempPath);
      await pipeline(response.body!, fileStream);

      // 2. Verificar hash SHA-256
      const actualChecksum = await calculateSHA256(tempPath);
      if (actualChecksum !== artifact.checksum) {
        await this.logFailure('MODULE_CHECKSUM_MISMATCH', {
          moduleName: artifact.name,
          expected: artifact.checksum,
          actual: actualChecksum,
        });
        throw new Error('Checksum del módulo no coincide');
      }

      return tempPath;
    } catch (error) {
      // 3. Limpiar archivo temporal en caso de fallo
      await this.cleanup(tempPath);
      throw error;
    }
  }

  private async cleanup(filePath: string): Promise<void> {
    try {
      const { unlink } = await import('fs/promises');
      await unlink(filePath);
    } catch {
      // Ignorar errores de limpieza
    }
  }

  private async logFailure(action: string, metadata: any): Promise<void> {
    await registrarEventoAuditoria({
      userId: null,
      action,
      resource: 'module-download',
      metadata,
      ipAddress: 'system',
    });
  }
}
```

### module-installer.service.ts

```typescript
import { createReadStream } from 'fs';
import { createGunzip } from 'zlib';
import { extract } from 'tar';
import { join } from 'path';
import { mkdir, readFile, rm } from 'fs/promises';
import { ModuleArtifact, ModuleManifest } from '../types/module.types';
import { ModuleDownloaderService } from './module-downloader.service';
import { IntegrityVerifierService } from './integrity-verifier.service';
import { prisma } from '@/lib/prisma';
import { registrarEventoAuditoria } from '@/core/audit/services/audit-logger.service';

const MODULES_DIR = './modulos-activos';

export class ModuleInstallerService {
  private downloader = new ModuleDownloaderService();
  private verifier = new IntegrityVerifierService();

  async installModule(artifact: ModuleArtifact): Promise<void> {
    let tempPath: string | null = null;

    try {
      // 1. Descargar módulo (ya verifica checksum)
      tempPath = await this.downloader.downloadModule(artifact);

      // 2. Extraer manifiesto para verificar firma
      const manifestPath = join(tempPath, 'manifest.json');
      await this.extractFile(tempPath, 'manifest.json', manifestPath);
      
      const manifestContent = await readFile(manifestPath, 'utf-8');
      const manifest: ModuleManifest = JSON.parse(manifestContent);

      // 3. Verificar firma ECDSA P-256 del manifiesto
      const isSignatureValid = await this.verifier.verifySignature(
        manifestContent,
        artifact.signature
      );

      if (!isSignatureValid) {
        await this.logFailure('MODULE_SIGNATURE_INVALID', {
          moduleName: artifact.name,
        });
        throw new Error('Firma del módulo inválida');
      }

      // 4. Extraer módulo completo a directorio de módulos activos
      const moduleDir = join(MODULES_DIR, artifact.name);
      await mkdir(moduleDir, { recursive: true });
      await extract({ file: tempPath, cwd: moduleDir });

      // 5. Registrar instalación en BD
      await prisma.installedModule.create({
        data: {
          moduleName: artifact.name,
          version: artifact.version,
          checksum: artifact.checksum,
          signature: artifact.signature,
          isActive: true,
        },
      });

      // 6. Registrar éxito en auditoría
      await registrarEventoAuditoria({
        userId: null,
        action: 'MODULE_INSTALLED',
        resource: `module:${artifact.name}`,
        metadata: { version: artifact.version },
        ipAddress: 'system',
      });
    } catch (error) {
      await this.logFailure('MODULE_INSTALLATION_FAILED', {
        moduleName: artifact.name,
        error: error.message,
      });
      throw error;
    } finally {
      // 7. Limpiar archivo temporal
      if (tempPath) {
        await rm(tempPath, { recursive: true, force: true });
      }
    }
  }

  private async extractFile(
    archivePath: string,
    fileName: string,
    outputPath: string
  ): Promise<void> {
    const stream = createReadStream(archivePath).pipe(createGunzip());
    await extract({ file: stream as any, cwd: outputPath, filter: (p) => p === fileName });
  }

  private async logFailure(action: string, metadata: any): Promise<void> {
    await registrarEventoAuditoria({
      userId: null,
      action,
      resource: 'module-installation',
      metadata,
      ipAddress: 'system',
    });
  }
}
```

## ✅ CRITERIOS DE ACEPTACIÓN

1. ✅ Descarga del artefacto del módulo a una carpeta temporal
2. ✅ Verificación obligatoria de hash SHA-256 del archivo descargado contra el valor esperado
3. ✅ Verificación de firma digital ECDSA P-256 del manifiesto del módulo
4. ✅ Solo si ambas verificaciones pasan, el módulo se extrae a `modulos-activos/<modulo>/`
5. ✅ Si falla alguna verificación, se elimina el archivo temporal y se audita el intento
6. ✅ Registro de instalación exitosa en tabla `InstalledModule`
7. ✅ Eventos de auditoría para: descarga exitosa, checksum mismatch, firma inválida, instalación fallida
8. ✅ Limpieza garantizada de archivos temporales (incluso en casos de error)
9. ✅ TypeScript estricto: todos los tipos definidos
10. ✅ Servicios testeables con inyección de dependencias

## 📚 REFERENCIAS NORMATIVAS

- **ADR-001**: Arquitectura Core + Módulos Descargables
- **ADR-007**: Sistema de Descarga de Módulos
- **ESPEC-007**: Sistema de Descarga de Módulos
- **NIST SP 800-53 CM-5**: Control de Acceso a Medios
- **NIST SP 800-53 SI-7**: Integridad de Software
- **ISO/IEC 27001:2022 A.8.28**: Pruebas de Seguridad en el Desarrollo

## 🔧 DEPENDENCIAS TÉCNICAS

```json
{
  "dependencies": {
    "tar": "^6.2.0",
    "@prisma/client": "^5.8.0"
  }
}
```
