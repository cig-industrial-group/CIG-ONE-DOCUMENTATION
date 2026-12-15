# ESPEC-006: Sistema de Licencias

## Propósito

Definir el contrato completo del sistema de licencias de CIG ONE, incluyendo:

- Estructura del JWT de licencia.
- Flujo de activación.
- Flujo de validación periódica.
- Grace period y modo de solo lectura.
- Revocación de licencias.

## Estructura del JWT de Licencia

### Header

```json
{
  "alg": "ES256",
  "typ": "JWT"
}
```

### Payload

```json
{
  "iss": "cig-one-licensing",
  "sub": "LIC-2026-ABC123-XYZ789",
  "aud": "cig-one-core",
  "iat": 1733270400,
  "exp": 1764806400,
  "tipo": "SUSCRIPCION",
  "empresa": "Acme Manufacturing S.A. de C.V.",
  "modulos": ["manufacturing", "iqc", "supply"],
  "fingerprint": "sha256:a1b2c3d4e5f6...",
  "features": {
    "maxUsuarios": 50,
    "soporte": "COMPLETO"
  },
  "revocable": true
}
```

### Campos del Payload

| Campo         | Tipo    | Descripción                                                   |
| ------------- | ------- | ------------------------------------------------------------- |
| `iss`         | String  | Emisor del JWT (siempre `cig-one-licensing`).                 |
| `sub`         | String  | Subject (clave de la licencia).                               |
| `aud`         | String  | Audiencia (siempre `cig-one-core`).                           |
| `iat`         | Number  | Issued at (timestamp Unix).                                   |
| `exp`         | Number  | Expiration (timestamp Unix). Null si `tipo = LIFETIME`.       |
| `tipo`        | String  | Tipo de licencia: `DEMO`, `TRIAL`, `LIFETIME`, `SUSCRIPCION`. |
| `empresa`     | String  | Razón social del cliente.                                     |
| `modulos`     | Array   | Lista de módulos autorizados.                                 |
| `fingerprint` | String  | Hash SHA-256 de la instalación.                               |
| `features`    | Object  | Características adicionales (`maxUsuarios`, `soporte`, etc.). |
| `revocable`   | Boolean | Si la licencia puede ser revocada.                            |

### Firma

```typescript
ES256(base64url(header) + '.' + base64url(payload), clave_privada_servidor_licencias);
```

## Tipos de Licencia

### DEMO

- **Duración:** 7 días.
- **Módulos:** Limitados (solo Manufacturing).
- **Características:** Marca de agua "DEMO" en UI, sin soporte.
- **Revocable:** Sí.

### TRIAL

- **Duración:** 30 días.
- **Módulos:** Todos los módulos disponibles.
- **Características:** Sin marca de agua, soporte básico.
- **Revocable:** Sí.

### LIFETIME

- **Duración:** Perpetua (sin expiración).
- **Módulos:** Los adquiridos por el cliente.
- **Características:** Actualizaciones mayores con costo adicional, soporte completo.
- **Revocable:** No (solo por incumplimiento legal).

### SUSCRIPCION

- **Duración:** Mensual o anual (renovación automática).
- **Módulos:** Los adquiridos por el cliente.
- **Características:** Soporte completo, actualizaciones incluidas.
- **Revocable:** Sí (si no se renueva).

## Flujo de Activación

### Request del Core al Servidor

**HTTP:**

```http
POST https://lic.cig-one.com/activar
Content-Type: application/json
```

**Body:**

```json
{
  "clave": "LIC-2026-ABC123-XYZ789",
  "fingerprint": "sha256:a1b2c3d4e5f6..."
}
```

### Respuesta del Servidor (Éxito)

```json
{
  "ok": true,
  "jwt": "eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Respuesta del Servidor (Error)

```json
{
  "ok": false,
  "error": "LICENCIA_REVOCADA",
  "mensaje": "La licencia ha sido revocada por incumplimiento de contrato"
}
```

## Flujo de Validación Periódica

### Request del Core al Servidor

**HTTP:**

```http
POST https://lic.cig-one.com/validar
Content-Type: application/json
```

**Body:**

```json
{
  "clave": "LIC-2026-ABC123-XYZ789",
  "fingerprint": "sha256:a1b2c3d4e5f6..."
}
```

### Respuesta del Servidor (Éxito)

```json
{
  "ok": true,
  "jwt": "eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCJ9...",
  "revocada": false
}
```

### Respuesta del Servidor (Revocada)

```json
{
  "ok": true,
  "jwt": null,
  "revocada": true
}
```

## Grace Period

### Lógica

```typescript
const GRACE_PERIOD_HORAS = 72;

async function validarConGracePeriod() {
  const licencia = await db.licencia.findFirst({
    where: { activa: true },
  });

  try {
    const respuesta = await fetch(bootstrap.licencias.validacionUrl, {
      method: 'POST',
      body: JSON.stringify({
        clave: licencia.clave,
        fingerprint: licencia.fingerprint,
      }),
    });

    const data = await respuesta.json();

    if (data.revocada) {
      // Revocación inmediata
      await db.licencia.update({
        where: { id: licencia.id },
        data: { activa: false },
      });

      return { estado: 'REVOCADA' };
    }

    // Validación exitosa
    await db.licencia.update({
      where: { id: licencia.id },
      data: {
        jwtFirmado: data.jwt,
        ultimaValidacionExitosa: new Date(),
        intentosFallidos: 0,
      },
    });

    return { estado: 'VALIDA' };
  } catch (error) {
    // Error de red → grace period
    const horasDesdeUltimaValidacion =
      (Date.now() - licencia.ultimaValidacionExitosa.getTime()) / (1000 * 60 * 60);

    if (horasDesdeUltimaValidacion < GRACE_PERIOD_HORAS) {
      return { estado: 'GRACE_PERIOD' };
    } else {
      return { estado: 'MODO_SOLO_LECTURA' };
    }
  }
}
```

## Modo de Solo Lectura

### Operaciones Permitidas

- GET (consultas).
- Exportación de datos.
- Generación de reportes.

### Operaciones Bloqueadas

- POST (creación).
- PATCH (modificación).
- DELETE (eliminación).

### Implementación

```typescript
export async function verificarModoEscritura() {
  const licencia = await db.licencia.findFirst({
    where: { activa: true },
  });

  if (!licencia) {
    throw new Error('NO_HAY_LICENCIA');
  }

  const horasDesdeUltimaValidacion =
    (Date.now() - licencia.ultimaValidacionExitosa.getTime()) / (1000 * 60 * 60);

  if (horasDesdeUltimaValidacion >= GRACE_PERIOD_HORAS) {
    throw new Error('MODO_SOLO_LECTURA');
  }
}

// Uso en rutas API
export async function POST(request: Request) {
  await verificarModoEscritura(); // Lanza error si está en modo solo lectura

  // ... lógica de creación ...
}
```

## Seguridad

### 1. Firma Criptográfica

- **Algoritmo:** ECDSA con curva P-256.
- El servidor de licencias firma cada JWT con su clave privada.
- El Core valida la firma con la clave pública embebida.

### 2. Fingerprint

- Hash SHA-256 de hostname + MAC address + ID de instalación.
- Previene la copia de la licencia a otro servidor.
- Se registra en el servidor de licencias en la primera activación.

### 3. Revocación

- El servidor puede revocar una licencia en cualquier momento.
- La revocación se propaga en la siguiente validación (cada 24h).
- Si la licencia está en grace period, la revocación no se aplica hasta que termine el grace period.

### 4. Protección contra Manipulación del Reloj

- El servidor de licencias registra la hora de cada validación.
- Si detecta que el cliente está enviando validaciones con timestamps inconsistentes, puede marcar la licencia como sospechosa.

## Cumplimiento Normativo

- **ISO/IEC 27001 A.8.15:** Control de integridad del software (validación de licencia).
- **NIST SP 800-53 SC-28:** Protección de la información en reposo (licencia en caché firmada).
- **OWASP ASVS 4.2:** Autenticación y gestión de sesiones (validación de licencia como parte de la autenticación del sistema).
