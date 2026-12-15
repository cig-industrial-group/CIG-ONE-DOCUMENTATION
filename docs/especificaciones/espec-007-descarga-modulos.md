# ESPEC-007: Sistema de Descarga de Módulos

## Propósito

Definir el contrato completo del sistema de descarga de módulos desde el repositorio oficial (GitHub Releases), incluyendo:

- Estructura del paquete de módulo.
- Validación de integridad (SHA-256).
- Validación de firma criptográfica.
- Instalación en directorio aislado.
- Actualización de módulos.

## Estructura del Paquete de Módulo

### Formato

- **Archivo:** `<modulo>-<version>.tar.gz` (ejemplo: `manufacturing-1.2.0.tar.gz`).
- **Compresión:** gzip.
- **Formato de archivo:** tar.

### Contenido del Paquete

```text
manufacturing-1.2.0/
├── manifiesto.json          # Metadatos del módulo (firmado)
├── package.json             # Dependencias del módulo
├── src/
│   ├── app/                 # Rutas del módulo
│   │   └── (manufacturing)/
│   ├── modulos/
│   │   └── manufacturing/   # Lógica del módulo
│   └── lib/                 # Utilidades específicas del módulo
├── prisma/
│   └── schema.prisma        # Esquema de base de datos del módulo
├── scripts/                 # Scripts de migración, pruebas, etc.
└── README.md                # Documentación del módulo
```

### manifiesto.json

```json
{
  "clave": "manufacturing",
  "nombre": "Manufacturing",
  "version": "1.2.0",
  "descripcion": "Módulo de gestión de manufactura",
  "autor": "CIG ONE",
  "coreMinimo": "1.0.0",
  "dependencias": [],
  "permisos": [
    "manufacturing.almacen.ver",
    "manufacturing.almacen.gestionar",
    "manufacturing.movimientos.crear"
  ],
  "rutas": ["/manufacturing/almacen", "/manufacturing/movimientos"],
  "firma": "eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Campos del Manifiesto

| Campo          | Tipo   | Descripción                                                      |
| -------------- | ------ | ---------------------------------------------------------------- |
| `clave`        | String | Clave única del módulo (ejemplo: `manufacturing`).               |
| `nombre`       | String | Nombre visible del módulo.                                       |
| `version`      | String | Versión semántica (ejemplo: `1.2.0`).                            |
| `descripcion`  | String | Descripción del módulo.                                          |
| `autor`        | String | Autor del módulo.                                                |
| `coreMinimo`   | String | Versión mínima del Core requerida.                               |
| `dependencias` | Array  | Lista de módulos de los que depende (vacío si es independiente). |
| `permisos`     | Array  | Lista de permisos que introduce el módulo.                       |
| `rutas`        | Array  | Lista de rutas que expone el módulo.                             |
| `firma`        | String | JWT firmado con clave privada del proveedor.                     |

## Validación de Integridad (SHA-256)

### Cálculo del Hash

```typescript
import { createHash } from 'crypto';
import { readFileSync } from 'fs';

function calcularSHA256(rutaArchivo: string): string {
  const contenido = readFileSync(rutaArchivo);
  const hash = createHash('sha256');
  hash.update(contenido);
  return `sha256:${hash.digest('hex')}`;
}
```

### Comparación con Hash Esperado

```typescript
async function validarIntegridad(rutaArchivo: string, hashEsperado: string): Promise<boolean> {
  const hashCalculado = calcularSHA256(rutaArchivo);
  return hashCalculado === hashEsperado;
}
```

## Validación de Firma Criptográfica

### Payload del JWT (Firma del Manifiesto)

```json
{
  "iss": "cig-one-modules",
  "aud": "cig-one-core",
  "iat": 1733270400,
  "manifiestoHash": "sha256:a1b2c3d4e5f6..."
}
```

**`manifiestoHash`:** Hash SHA-256 del manifiesto (sin incluir firma).

### Validación

```typescript
import { createPublicKey, createVerify } from 'crypto';

const CLAVE_PUBLICA_MODULOS =
  '-----BEGIN PUBLIC KEY-----\nMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE...\n-----END PUBLIC KEY-----';

function validarFirmaManifiesto(manifiesto: any): boolean {
  const jwt = manifiesto.firma;
  const [header, payload, signature] = jwt.split('.');

  // Calcular hash del manifiesto (sin firma)
  const manifiestoSinFirma = { ...manifiesto };
  delete manifiestoSinFirma.firma;

  const manifiestoHash = calcularSHA256(JSON.stringify(manifiestoSinFirma));

  // Decodificar payload del JWT
  const payloadDecodificado = JSON.parse(Buffer.from(payload, 'base64').toString());

  // Verificar que el hash coincide
  if (payloadDecodificado.manifiestoHash !== manifiestoHash) {
    return false;
  }

  // Validar firma
  const verify = createVerify('SHA256');
  verify.update(`${header}.${payload}`);
  verify.end();

  const publicKey = createPublicKey(CLAVE_PUBLICA_MODULOS);
  return verify.verify(publicKey, Buffer.from(signature, 'base64'));
}
```

## Flujo de Descarga e Instalación

### Paso 1: Descargar Paquete

```typescript
async function descargarModulo(url: string, token: string, rutaDestino: string): Promise<void> {
  const respuesta = await fetch(url, {
    headers: {
      Authorization: `token ${token}`,
      Accept: 'application/octet-stream',
    },
  });

  if (!respuesta.ok) {
    throw new Error(`DESCARGA_FALLIDA_${respuesta.status}`);
  }

  const buffer = await respuesta.arrayBuffer();
  writeFileSync(rutaDestino, Buffer.from(buffer));
}
```

### Paso 2: Validar Integridad

```typescript
const hashCalculado = calcularSHA256(rutaArchivoDescargado);

if (hashCalculado !== hashEsperado) {
  unlinkSync(rutaArchivoDescargado);
  throw new Error('HASH_INVALIDO');
}
```

### Paso 3: Extraer Paquete

```typescript
import { extract } from 'tar';

async function extraerPaquete(rutaArchivo: string, rutaDestino: string): Promise<void> {
  await extract({
    file: rutaArchivo,
    cwd: rutaDestino,
  });
}
```

### Paso 4: Validar Firma del Manifiesto

```typescript
const manifiesto = JSON.parse(readFileSync(`${rutaDestino}/manifiesto.json`, 'utf-8'));

if (!validarFirmaManifiesto(manifiesto)) {
  rmSync(rutaDestino, { recursive: true });
  throw new Error('FIRMA_INVALIDA');
}
```

### Paso 5: Registrar en Base de Datos

```typescript
await db.moduloInstalado.upsert({
  where: { clave: manifiesto.clave },
  update: {
    nombre: manifiesto.nombre,
    version: manifiesto.version,
    rutaInstalacion: rutaDestino,
    hashIntegridad: hashCalculado,
    firmaValida: true,
    actualizadoEn: new Date(),
  },
  create: {
    clave: manifiesto.clave,
    nombre: manifiesto.nombre,
    version: manifiesto.version,
    rutaInstalacion: rutaDestino,
    hashIntegridad: hashCalculado,
    firmaValida: true,
    activo: true,
  },
});
```

## Actualización de Módulos

### Flujo

1. Descargar nueva versión del módulo.
2. Validar integridad (SHA-256).
3. Validar firma del manifiesto.
4. Hacer backup del directorio actual (`modulos-activos/<clave>-backup-<timestamp>/`).
5. Extraer nueva versión en `modulos-activos/<clave>/`.
6. Actualizar registro en `ModuloInstalado`.
7. Si falla, restaurar backup.

### Implementación

```typescript
async function actualizarModulo(clave: string, url: string, hashEsperado: string): Promise<void> {
  const moduloActual = await db.moduloInstalado.findUnique({
    where: { clave },
  });

  if (!moduloActual) {
    throw new Error('MODULO_NO_INSTALADO');
  }

  // Backup
  const rutaBackup = `${moduloActual.rutaInstalacion}-backup-${Date.now()}`;

  cpSync(moduloActual.rutaInstalacion, rutaBackup, {
    recursive: true,
  });

  try {
    // Descargar nueva versión
    const rutaTemporal = `/tmp/${clave}-${Date.now()}.tar.gz`;

    await descargarModulo(url, token, rutaTemporal);

    // Validar integridad
    const hashCalculado = calcularSHA256(rutaTemporal);

    if (hashCalculado !== hashEsperado) {
      throw new Error('HASH_INVALIDO');
    }

    // Extraer
    const rutaDestino = moduloActual.rutaInstalacion;

    rmSync(rutaDestino, { recursive: true });

    await extraerPaquete(rutaTemporal, rutaDestino);

    // Validar firma
    const manifiesto = JSON.parse(readFileSync(`${rutaDestino}/manifiesto.json`, 'utf-8'));

    if (!validarFirmaManifiesto(manifiesto)) {
      throw new Error('FIRMA_INVALIDA');
    }

    // Actualizar BD
    await db.moduloInstalado.update({
      where: { clave },
      data: {
        version: manifiesto.version,
        hashIntegridad: hashCalculado,
        actualizadoEn: new Date(),
      },
    });

    // Eliminar backup y archivo temporal
    rmSync(rutaBackup, { recursive: true });
    unlinkSync(rutaTemporal);
  } catch (error) {
    // Restaurar backup
    rmSync(moduloActual.rutaInstalacion, { recursive: true });

    cpSync(rutaBackup, moduloActual.rutaInstalacion, {
      recursive: true,
    });

    rmSync(rutaBackup, { recursive: true });

    throw error;
  }
}
```

## Seguridad

### 1. Validación de Integridad

- SHA-256 del paquete descargado.
- Comparación con hash esperado de la licencia.

### 2. Validación de Firma

- ECDSA P-256 del manifiesto.
- Clave pública embebida en el Core.

### 3. Aislamiento de Directorios

- Cada módulo se instala en `modulos-activos/<clave>/`.
- No hay acceso entre módulos (a nivel de sistema de archivos).

### 4. Rollback Automático

- Si la instalación o actualización falla, se restaura el backup automáticamente.

## Cumplimiento Normativo

- **OWASP ASVS 5.3:** Protección de la cadena de suministro de software.
- **NIST SP 800-53 CM-5:** Control de acceso a la descarga de software.
- **ISO/IEC 27001 A.8.15:** Integridad de software impuesta por validación criptográfica.
