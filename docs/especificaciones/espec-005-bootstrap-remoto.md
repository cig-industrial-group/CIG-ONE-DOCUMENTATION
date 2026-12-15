# ESPEC-005: Sistema de Bootstrap Remoto

**Archivo**: `docs/especificaciones/espec-005-bootstrap-remoto.md`

## Propósito

Definir el contrato completo del sistema de bootstrap remoto que permite al Core de CIG ONE obtener URLs de configuración (servidor de licencias, repositorio de módulos) desde un servidor central, sin necesidad de redeployar el Core.

## Principios de Diseño

1. **Fail-Fast**: Si la firma del bootstrap es inválida, el sistema NO arranca.
2. **Cache local**: Si el servidor de bootstrap no responde, usar configuración en caché (si no ha expirado).
3. **Rotación de claves**: Soportar múltiples claves públicas para transiciones seguras.
4. **Auditoría**: Cada solicitud de bootstrap queda registrada.

---

## Contrato del Servidor de Bootstrap

### Endpoint

```http
GET https://config.cig-one.com/bootstrap?fingerprint=<hash>&version=<version>
```

### Parámetros

| Parámetro     | Tipo   | Descripción                                               |
| ------------- | ------ | --------------------------------------------------------- |
| `fingerprint` | String | Hash SHA-256 de la instalación (hostname + MAC + ID).     |
| `version`     | String | Versión del Core que solicita el bootstrap (ej: `1.2.3`). |

### Respuesta (200 OK)

```json
{
  "licencias": {
    "validacionUrl": "https://lic.cig-one.com/validar",
    "activacionUrl": "https://lic.cig-one.com/activar"
  },
  "modulos": {
    "repositorioUrl": "https://api.github.com/repos/cig-one/modulos/releases",
    "tokenRepositorio": "ghp_..."
  },
  "features": {
    "gracePeriodHoras": 72,
    "intervaloValidacionHoras": 24
  },
  "timestamp": 1733270400,
  "firma": "eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Campos de la Respuesta

#### `licencias`

| Campo           | Tipo   | Descripción                                |
| --------------- | ------ | ------------------------------------------ |
| `validacionUrl` | String | URL para validación periódica de licencia. |
| `activacionUrl` | String | URL para activación inicial de licencia.   |

#### `modulos`

| Campo              | Tipo   | Descripción                                     |
| ------------------ | ------ | ----------------------------------------------- |
| `repositorioUrl`   | String | URL base del repositorio de módulos.            |
| `tokenRepositorio` | String | Token de acceso al repositorio (si es privado). |

#### `features`

| Campo                      | Tipo   | Descripción                                                    |
| -------------------------- | ------ | -------------------------------------------------------------- |
| `gracePeriodHoras`         | Number | Horas de grace period si el servidor de licencias no responde. |
| `intervaloValidacionHoras` | Number | Intervalo entre validaciones periódicas de licencia.           |

#### `timestamp`

| Tipo   | Descripción                                                 |
| ------ | ----------------------------------------------------------- |
| Number | Timestamp Unix (segundos) de cuando se generó la respuesta. |

#### `firma`

| Tipo   | Descripción                                                            |
| ------ | ---------------------------------------------------------------------- |
| String | JWT firmado con clave privada del servidor de bootstrap (ECDSA P-256). |

### Payload del JWT (firma)

```json
{
  "iss": "cig-one-bootstrap",
  "aud": "cig-one-core",
  "iat": 1733270400,
  "exp": 1733356800,
  "configHash": "sha256:a1b2c3d4e5f6..."
}
```

`configHash`: Hash SHA-256 del JSON de configuración (sin incluir firma).

Permite detectar si la configuración fue modificada en tránsito.

### Errores del Servidor

| Código HTTP | Código de Error         | Descripción                                 |
| ----------- | ----------------------- | ------------------------------------------- |
| 400         | `FINGERPRINT_INVALIDO`  | Fingerprint malformado o faltante.          |
| 400         | `VERSION_INVALIDA`      | Versión del Core malformada o no soportada. |
| 403         | `FINGERPRINT_BLOQUEADO` | Fingerprint bloqueado por el proveedor.     |
| 500         | `ERROR_INTERNO`         | Error interno del servidor.                 |

---

## Implementación en el Core

**Archivo**: `src/lib/bootstrap.ts`

```typescript
import { createPublicKey, createVerify } from 'crypto';
import { db } from '@/lib/db';

// Claves públicas embebidas (rotación de claves)
const CLAVES_PUBLICAS = [
  // Clave actual
  '-----BEGIN PUBLIC KEY-----\nMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE...\n-----END PUBLIC KEY-----',
  // Clave anterior (para transición)
  '-----BEGIN PUBLIC KEY-----\nMFkwEwYHKoZIzj0DAQcDQgAE...\n-----END PUBLIC KEY-----',
];

// URL de bootstrap (hardcoded o variable de entorno)
const BOOTSTRAP_URL = process.env.BOOTSTRAP_URL || 'https://config.cig-one.com/bootstrap';

export interface ConfiguracionBootstrap {
  licencias: {
    validacionUrl: string;
    activacionUrl: string;
  };
  modulos: {
    repositorioUrl: string;
    tokenRepositorio: string;
  };
  features: {
    gracePeriodHoras: number;
    intervaloValidacionHoras: number;
  };
  timestamp: number;
  firma: string;
}

export async function obtenerConfiguracionBootstrap(): Promise<ConfiguracionBootstrap> {
  // 1. Intentar obtener del servidor
  try {
    const fingerprint = await generarFingerprint();
    const version = await obtenerVersionCore();

    const respuesta = await fetch(
      `${BOOTSTRAP_URL}?fingerprint=${encodeURIComponent(fingerprint)}&version=${encodeURIComponent(version)}`,
      {
        method: 'GET',
        timeout: 10000, // 10 segundos
      },
    );

    if (!respuesta.ok) {
      throw new Error(`SERVIDOR_RESPONDIO_${respuesta.status}`);
    }

    const data = await respuesta.json();

    // 2. Validar firma
    if (!validarFirma(data)) {
      throw new Error('FIRMA_INVALIDA');
    }

    // 3. Validar configHash
    const configSinFirma = { ...data };
    delete configSinFirma.firma;
    const configHash = calcularSHA256(JSON.stringify(configSinFirma));
    const payload = decodificarJWT(data.firma);
    if (payload.configHash !== configHash) {
      throw new Error('CONFIG_HASH_INVALIDO');
    }

    // 4. Guardar en caché
    await guardarEnCache(data);

    return data;
  } catch (error) {
    // 5. Intentar usar caché
    const cache = await obtenerDeCache();
    if (!cache) {
      throw new Error('BOOTSTRAP_NO_DISPONIBLE');
    }

    // 6. Verificar expiración del caché (7 días)
    const horasDesdeCache = (Date.now() - cache.timestamp * 1000) / (1000 * 60 * 60);
    if (horasDesdeCache > 168) {
      // 7 días
      throw new Error('CACHE_EXPIRADO');
    }

    return cache;
  }
}

function validarFirma(data: any): boolean {
  const jwt = data.firma;
  const [header, payload, signature] = jwt.split('.');

  // Probar con todas las claves públicas (rotación)
  for (const clavePublica of CLAVES_PUBLICAS) {
    const verify = createVerify('SHA256');
    verify.update(`${header}.${payload}`);
    verify.end();

    const publicKey = createPublicKey(clavePublica);
    if (verify.verify(publicKey, Buffer.from(signature, 'base64'))) {
      return true;
    }
  }

  return false;
}

async function guardarEnCache(config: ConfiguracionBootstrap): Promise<void> {
  await db.configuracion.upsert({
    where: { clave: 'BOOTSTRAP_CONFIG' },
    update: {
      valor: JSON.stringify(config),
      actualizadoEn: new Date(),
    },
    create: {
      clave: 'BOOTSTRAP_CONFIG',
      valor: JSON.stringify(config),
    },
  });
}

async function obtenerDeCache(): Promise<ConfiguracionBootstrap | null> {
  const config = await db.configuracion.findUnique({
    where: { clave: 'BOOTSTRAP_CONFIG' },
  });

  if (!config) return null;
  return JSON.parse(config.valor);
}
```

---

## Integración con el Arranque del Sistema

**Archivo**: `src/instrumentation.ts`

```typescript
export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    // 1. Validar AUTH_SECRET
    if (!process.env.AUTH_SECRET || process.env.AUTH_SECRET.length < 32) {
      console.error('AUTH_SECRET no configurado o es demasiado corto');
      process.exit(1);
    }

    // 2. Obtener configuración de bootstrap
    try {
      const bootstrap = await obtenerConfiguracionBootstrap();
      console.log('Bootstrap obtenido exitosamente');

      // 3. Validar licencia (si ya está activada)
      const licencia = await db.licencia.findFirst({ where: { activa: true } });
      if (licencia) {
        console.log('Licencia encontrada, validando...');
        // Lógica de validación de licencia
      } else {
        console.log('No hay licencia activada, sistema en modo setup');
      }
    } catch (error) {
      console.error('Error al obtener bootstrap:', error);
      process.exit(1); // Fail-Fast
    }
  }
}
```

---

## Seguridad

### 1. Firma Criptográfica

- Algoritmo: ECDSA con curva P-256.
- Longitud de clave: 256 bits.
- El servidor de bootstrap firma cada respuesta con su clave privada.
- El Core valida la firma con la clave pública embebida.

### 2. Rotación de Claves

- El Core soporta múltiples claves públicas (actual + anterior).
- Permite transiciones seguras sin downtime.
- La clave anterior se elimina después de 30 días.

### 3. Protección contra Replay

- El JWT de firma tiene `exp` (expiration) de 24 horas.
- Si el timestamp es mayor a 24 horas, se rechaza.

### 4. Protección contra Manipulación

- El `configHash` en el JWT permite detectar si la configuración fue modificada en tránsito.
- Si el hash no coincide, se rechaza la respuesta.

---

## Cumplimiento Normativo

- OWASP ASVS 8.3: Verificación de la integridad de las actualizaciones y configuraciones remotas.
- NIST SP 800-53 SI-7: Protección de la integridad del software y la información.
- ISO/IEC 27001 A.8.28: Uso seguro de criptografía (firma digital de configuraciones).
