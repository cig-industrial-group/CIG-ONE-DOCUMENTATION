# ESPEC-004: Flujos Críticos del Sistema

**Archivo**: `docs/especificaciones/espec-004-flujos-criticos.md`

## Propósito

Documentar los flujos críticos del Core de CIG ONE mediante diagramas de secuencia y descripciones paso a paso. Estos flujos son la base para:

- Implementación de lógica de negocio.
- Pruebas E2E.
- Auditoría de seguridad.
- Onboarding de nuevos desarrolladores.

---

## Flujo 1: Instalación Inicial (Setup)

### Descripción

Flujo que ocurre la primera vez que se instala CIG ONE en un servidor.

### Diagrama de Secuencia

```text
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│  Admin   │ │ setup.sh │ │PostgreSQL│ │   Core   │
│ (humano) │ │          │ │          │ │          │
└────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘
     │            │            │            │
     │ 1. Ejecutar│            │            │
     │ ./setup.sh │            │            │
     │───────────>│            │            │
     │            │            │            │
     │            │ 2. Crear BD│            │
     │            │───────────>│            │
     │            │            │            │
     │            │ 3. Aplicar │            │
     │            │ migraciones│            │
     │            │───────────>│            │
     │            │            │            │
     │            │ 4. Ejecutar│            │
     │            │ seed.ts    │            │
     │            │───────────>│            │
     │            │            │            │
     │            │ 5. Generar │            │
     │            │ password  │            │
     │            │ aleatorio │            │
     │            │ (144 bits)│            │
     │            │            │            │
     │ 6. Mostrar │            │            │
     │ credenciales            │            │
     │ UNA VEZ    │            │            │
     │<───────────│            │            │
     │            │            │            │
     │            │ 7. Guardar │            │
     │            │ credenciales            │
     │            │ en archivo │            │
     │            │ (permisos 600)          │
     │            │            │            │
     │            │ 8. Compilar│            │
     │            │ aplicación │            │
     │            │───────────>│            │
     │            │            │            │
```

### Pasos Detallados

1. **Ejecutar `./setup.sh`**:

   - Verifica prerequisitos (PostgreSQL 16+, Bun, etc.).
   - Solicita `DATABASE_URL` si no está en `.env`.

2. **Crear base de datos**:

   - Ejecuta `CREATE DATABASE cig_one;`.
   - Crea usuario dedicado con permisos limitados.

3. **Aplicar migraciones**:

   - Ejecuta `bunx prisma migrate deploy`.
   - Crea todas las tablas del Core.

4. **Ejecutar seed**:

   - Ejecuta `bunx prisma db seed`.
   - Crea roles de sistema (`ADMIN_SISTEMA`, `ADMIN_OPERACIONES`, `AUDITOR`, `OPERADOR_BASE`).
   - Crea usuario `admin@cig.local` con rol `ADMIN_SISTEMA`.
   - Genera password aleatorio de 144 bits.
   - Establece `debeCambiarPassword = true`.

5. **Mostrar credenciales UNA VEZ**:

   ```text
   ═══════════════════════════════════════════════════════
   ⚠️ GUARDE ESTAS CREDENCIALES. NO SE MOSTRARÁN NUEVAMENTE.

   Usuario: admin@cig.local
   Contraseña: xK9#mP2$vL5@nQ8&rT1!wY4...

   ═══════════════════════════════════════════════════════
   ```

6. **Guardar credenciales en archivo**:

   - Archivo: `DATA_DIR/credenciales-iniciales.txt`.
   - Permisos: `chmod 600` (solo lectura para propietario).
   - Contenido: Mismas credenciales mostradas en consola.

7. **Compilar aplicación**:
   - Ejecuta `bun run build`.
   - Genera salida standalone en `.next/standalone/`.

### Post-condiciones

- Base de datos creada y poblada con datos iniciales.
- Usuario `admin@cig.local` existe con `debeCambiarPassword = true`.
- Archivo `credenciales-iniciales.txt` existe con permisos 600.
- Aplicación compilada y lista para arrancar.

---

## Flujo 2: Primer Inicio de Sesión y Cambio Obligatorio de Contraseña

### Descripción

Flujo que ocurre cuando el administrador inicia sesión por primera vez.

### Diagrama de Secuencia

```text
┌──────────┐ ┌──────────┐ ┌──────────┐
│  Admin   │ │    UI    │ │   API    │
│ (humano) │ │          │ │          │
└────┬─────┘ └────┬─────┘ └────┬─────┘
     │            │            │
     │ 1. POST    │            │
     │ /api/auth/ │            │
     │ login      │            │
     │────────────────────────>│
     │            │            │
     │            │ 2. Validar │
     │            │ credenciales
     │            │ (Argon2id) │
     │            │<───────────│
     │            │            │
     │            │ 3. Detectar│
     │            │ debeCambiar
     │            │ Password=true
     │            │<───────────│
     │            │            │
     │ 4. Respuesta            │
     │ con flag    │            │
     │ debeCambiar │            │
     │ Password=true            │
     │<────────────────────────│
     │            │            │
     │ 5. Redirigir│           │
     │ a pantalla  │           │
     │ cambio pass │           │
     │<───────────│            │
     │            │            │
     │ 6. Ingresar │            │
     │ password    │            │
     │ actual + nueva           │
     │────────────────────────>│
     │            │            │
     │            │ 7. Validar │
     │            │ password actual
     │            │ (Argon2id) │
     │            │<───────────│
     │            │            │
     │            │ 8. Validar │
     │            │ complejidad
     │            │ password nueva
     │            │<───────────│
     │            │            │
     │            │ 9. Actualizar
     │            │ passwordHash
     │            │ (Argon2id) │
     │            │<───────────│
     │            │            │
     │            │ 10. Actualizar
     │            │ passwordCambiada
     │            │ En = now() │
     │            │<───────────│
     │            │            │
     │            │ 11. Establecer
     │            │ debeCambiar
     │            │ Password=false
     │            │<───────────│
     │            │            │
     │            │ 12. Eliminar
     │            │ archivo    │
     │            │ credenciales
     │            │<───────────│
     │            │            │
     │ 13. Respuesta           │
     │ exitosa    │            │
     │<────────────────────────│
     │            │            │
     │ 14. Redirigir            │
     │ a dashboard│            │
     │<───────────│            │
```

### Pasos Detallados

1. **POST `/api/auth/login`**:

   - Admin ingresa `admin@cig.local` y password inicial.
   - API valida credenciales con Argon2id.

2. **Detectar `debeCambiarPassword = true`**:

   - API retorna usuario con flag `debeCambiarPassword = true`.
   - Set-Cookie con JWT (sesión iniciada).

3. **Redirigir a pantalla de cambio de contraseña**:

   - UI detecta flag y redirige a `/cambiar-password`.
   - Muestra formulario con campos: password actual, password nueva, confirmar password nueva.

4. **Validar password actual**:

   - API verifica que password actual coincida con `passwordHash` (Argon2id).

5. **Validar complejidad de password nueva**:

   - Longitud mínima: 12 caracteres.
   - Al menos 1 mayúscula, 1 minúscula, 1 número, 1 símbolo.
   - No puede ser igual a password actual.

6. **Actualizar `passwordHash`**:

   - Genera nuevo hash con Argon2id.
   - Parámetros: `timeCost=3, memoryCost=65536, parallelism=4`.

7. **Actualizar `passwordCambiadaEn = now()`**:

   - Revoca todas las sesiones anteriores (cualquier JWT con `iat < passwordCambiadaEn` es inválido).

8. **Establecer `debeCambiarPassword = false`**:

   - Usuario ya no será redirigido a pantalla de cambio.

9. **Eliminar archivo `credenciales-iniciales.txt`**:

   - `fs.unlink(DATA_DIR/credenciales-iniciales.txt)`.
   - Si el archivo no existe, no falla (idempotente).

10. **Redirigir a dashboard**:
    - UI redirige a `/dashboard`.
    - Admin puede comenzar a usar el sistema.

### Post-condiciones

- Contraseña del administrador cambiada exitosamente.
- `passwordCambiadaEn` actualizado (sesiones anteriores revocadas).
- `debeCambiarPassword = false`.
- Archivo `credenciales-iniciales.txt` eliminado.
- Auditoría: Evento `PASSWORD_CAMBIADO` registrado.

---

## Flujo 3: Activación de Licencia

### Descripción

Flujo para activar una licencia mediante clave proporcionada por el proveedor.

### Diagrama de Secuencia

```text
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│  Admin   │ │   Core   │ │ Bootstrap│ │ Licencias│
│ (humano) │ │          │ │  Server  │ │  Server  │
└────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘
     │            │            │            │
     │ 1. Ingresar│            │            │
     │ clave licencia          │            │
     │───────────>│            │            │
     │            │            │            │
     │            │ 2. Obtener │            │
     │            │ activacionUrl           │
     │            │───────────>│            │
     │            │            │            │
     │            │ 3. Respuesta           │
     │            │ firmada    │            │
     │            │<───────────│            │
     │            │            │            │
     │            │ 4. Validar │            │
     │            │ firma      │            │
     │            │            │            │
     │            │ 5. Generar │            │
     │            │ fingerprint            │
     │            │            │            │
     │            │ 6. POST    │            │
     │            │ /activar   │            │
     │            │────────────────────────>│
     │            │            │            │
     │            │            │ 7. Validar │
     │            │            │ clave +    │
     │            │            │ fingerprint
     │            │            │<───────────│
     │            │            │            │
     │            │            │ 8. Generar │
     │            │            │ JWT firmado│
     │            │            │<───────────│
     │            │            │            │
     │            │ 9. Respuesta           │
     │            │ con JWT    │            │
     │            │<───────────────────────│
     │            │            │            │
     │            │ 10. Validar│            │
     │            │ firma JWT  │            │
     │            │            │            │
     │            │ 11. Guardar│            │
     │            │ licencia en BD          │
     │            │            │            │
     │ 12. Respuesta           │            │
     │ con módulos             │            │
     │ autorizados             │            │
     │<───────────│            │            │
     │            │            │            │
     │ 13. Descargar            │            │
     │ módulos    │            │            │
     │───────────>│            │            │
```

### Pasos Detallados

1. **Admin ingresa clave de licencia**:

   - UI: `/activar-licencia`.
   - Campo: `clave` (formato: `LIC-<AÑO>-<ALFANUMÉRICO>`).

2. **Core obtiene `activacionUrl` del bootstrap**:

   - Lee configuración de `Configuracion` (clave: `BOOTSTRAP_CONFIG`).
   - Si no existe, consulta servidor de bootstrap.

3. **Valida firma de respuesta de bootstrap**:

   - Usa clave pública embebida (ECDSA P-256).
   - Si firma inválida, falla con error `BOOTSTRAP_FIRMA_INVALIDA`.

4. **Genera fingerprint de la instalación**:

   - Hash SHA-256 de `hostname + MAC address + ID de instalación`.
   - ID de instalación se genera en `setup.sh` y se guarda en `DATA_DIR/instalacion-id`.

5. **POST al servidor de licencias**:

   ```json
   {
     "clave": "LIC-2026-ABC123-XYZ789",
     "fingerprint": "sha256:a1b2c3d4e5f6..."
   }
   ```

6. **Servidor valida clave y fingerprint**:

   - Verifica que la clave existe y no está revocada.
   - Verifica que el fingerprint coincide con el registrado (si ya fue activada).
   - Si es primera activación, registra fingerprint.

7. **Servidor genera JWT firmado**:

   ```json
   {
     "iss": "cig-one-licensing",
     "sub": "LIC-2026-ABC123-XYZ789",
     "aud": "cig-one-core",
     "iat": 1733270400,
     "exp": 1764806400,
     "tipo": "SUSCRIPCION",
     "empresa": "Acme Manufacturing S.A. de C.V.",
     "modulos": ["manufacturing", "iqc"],
     "fingerprint": "sha256:a1b2c3d4e5f6..."
   }
   ```

   Firma con clave privada del servidor (ECDSA P-256).

8. **Core valida firma del JWT**:

   - Usa clave pública embebida.
   - Si firma inválida, falla con error `LICENCIA_FIRMA_INVALIDA`.

9. **Guarda licencia en base de datos**:

   Inserta en tabla `Licencia`:

   ```json
   {
     "clave": "LIC-2026-ABC123-XYZ789",
     "empresa": "Acme Manufacturing S.A. de C.V.",
     "tipo": "SUSCRIPCION",
     "modulos": "[\"manufacturing\", \"iqc\"]",
     "fechaInicio": "2026-12-04T00:00:00Z",
     "fechaExpiracion": "2027-12-04T00:00:00Z",
     "jwtFirmado": "eyJhbGciOiJFUzI1NiIs...",
     "fingerprint": "sha256:a1b2c3d4e5f6...",
     "activa": true,
     "ultimaValidacionExitosa": "2026-12-04T10:30:00Z"
   }
   ```

10. **Retorna módulos autorizados**:

    - Core decodifica JWT (sin validar firma, ya validada).
    - Extrae lista de módulos autorizados.
    - Consulta servidor de bootstrap para obtener URLs de descarga.
    - Retorna lista con URLs y hashes esperados.

11. **Admin descarga módulos**:
    - UI muestra lista de módulos autorizados.
    - Admin hace clic en "Descargar" para cada módulo.
    - Se ejecuta Flujo 5 (Descarga de Módulos).

### Post-condiciones

- Licencia activada y guardada en base de datos.
- Fingerprint registrado en servidor de licencias.
- Módulos autorizados disponibles para descarga.
- Auditoría: Evento `LICENCIA_ACTIVADA` registrado.

---

## Flujo 4: Validación Periódica de Licencia (con Grace Period)

### Descripción

Flujo que ocurre cada 24 horas para validar la licencia contra el servidor.

### Diagrama de Secuencia

```text
┌──────────┐     ┌──────────┐     ┌──────────┐
│   Cron   │     │   Core   │     │ Licencias│
│   (24h)  │     │          │     │  Server  │
└────┬─────┘     └────┬─────┘     └────┬─────┘
     │                │                │
     │ 1. Trigger     │                │
     │ validación     │                │
     │───────────────>│                │
     │                │                │
     │                │ 2. POST        │
     │                │ /validar       │
     │                │───────────────>│
     │                │                │
     │                │ 3. Validar     │
     │                │ clave +        │
     │                │ fingerprint    │
     │                │<───────────────│
     │                │                │
     │                │ 4a. Éxito      │
     │                │ (licencia      │
     │                │ válida)        │
     │                │<───────────────│
     │                │                │
     │                │ 5a. Actualizar │
     │                │ ultimaValidac  │
     │                │ ionExitosa     │
     │                │                │
     │                │ 4b. Fallo      │
     │                │ (error de red) │
     │                │<───────────────│
     │                │                │
     │                │ 5b. Verificar  │
     │                │ grace period   │
     │                │                │
     │                │ 6b. < 72h      │
     │                │ → Continuar    │
     │                │                │
     │                │ 6b. ≥ 72h      │
     │                │ → Modo solo    │
     │                │   lectura      │
     │                │                │
     │                │ 4c. Revocada   │
     │                │<───────────────│
     │                │                │
     │                │ 5c. Bloquear   │
     │                │ escrituras     │
```

### Lógica de Grace Period

```typescript
async function validarLicencia() {
  const licencia = await db.licencia.findFirst({ where: { activa: true } });
  if (!licencia) throw new Error('NO_HAY_LICENCIA');

  try {
    // Intentar validación online
    const respuesta = await fetch(bootstrap.licencias.validacionUrl, {
      method: 'POST',
      body: JSON.stringify({
        clave: licencia.clave,
        fingerprint: licencia.fingerprint,
      }),
    });

    if (respuesta.ok) {
      const data = await respuesta.json();

      if (data.revocada) {
        // Licencia revocada → bloqueo inmediato
        await db.licencia.update({
          where: { id: licencia.id },
          data: { activa: false },
        });
        registrarAuditoria('LICENCIA_REVOCADA', { clave: licencia.clave });
        return { estado: 'REVOCADA' };
      }

      // Validación exitosa → actualizar timestamps
      await db.licencia.update({
        where: { id: licencia.id },
        data: {
          jwtFirmado: data.jwtFirmado,
          ultimaValidacion: new Date(),
          ultimaValidacionExitosa: new Date(),
          intentosFallidos: 0,
        },
      });
      return { estado: 'VALIDA' };
    } else {
      throw new Error('SERVIDOR_NO_RESPONDIO');
    }
  } catch (error) {
    // Error de red → verificar grace period
    const horasDesdeUltimaValidacion =
      (Date.now() - licencia.ultimaValidacionExitosa.getTime()) / (1000 * 60 * 60);

    await db.licencia.update({
      where: { id: licencia.id },
      data: {
        ultimaValidacion: new Date(),
        intentosFallidos: { increment: 1 },
      },
    });

    if (horasDesdeUltimaValidacion < 72) {
      // Grace period → continuar operando
      registrarAuditoria('LICENCIA_GRACE_PERIOD', {
        horasDesdeUltimaValidacion,
      });
      return { estado: 'GRACE_PERIOD' };
    } else {
      // Grace period expirado → modo solo lectura
      registrarAuditoria('LICENCIA_MODO_SOLO_LECTURA', {
        horasDesdeUltimaValidacion,
      });
      return { estado: 'MODO_SOLO_LECTURA' };
    }
  }
}
```

### Estados del Sistema

| Estado              | Descripción                                              | Operaciones Permitidas                |
| ------------------- | -------------------------------------------------------- | ------------------------------------- |
| `VALIDA`            | Licencia validada exitosamente                           | Todas (lectura + escritura)           |
| `GRACE_PERIOD`      | Servidor no responde, pero < 72h desde última validación | Todas (lectura + escritura)           |
| `MODO_SOLO_LECTURA` | Servidor no responde y ≥ 72h desde última validación     | Solo lectura (consultas, exportación) |
| `REVOCADA`          | Licencia revocada por el proveedor                       | Ninguna (bloqueo total)               |

### Post-condiciones

- Licencia validada (éxito) o grace period aplicado (fallo).
- Timestamps actualizados en base de datos.
- Auditoría: Evento `LICENCIA_VALIDADA` o `LICENCIA_GRACE_PERIOD` registrado.

---

## Flujo 5: Descarga e Instalación de Módulo

### Descripción

Flujo para descargar un módulo desde el repositorio e instalarlo en el sistema.

### Diagrama de Secuencia

```text
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Admin   │     │   Core   │     │ Bootstrap│     │  GitHub  │
│ (humano) │     │          │     │  Server  │     │ Releases │
└────┬─────┘     └────┬─────┘     └────┬─────┘     └────┬─────┘
     │                │                │                │
     │ 1. POST        │                │                │
     │ /api/modulos/  │                │                │
     │ descargar      │                │                │
     │───────────────>│                │                │
     │                │                │                │
     │                │ 2. Verificar   │                │
     │                │ módulo en      │                │
     │                │ licencia       │                │
     │                │                │                │
     │                │ 3. Obtener     │                │
     │                │ URL descarga   │                │
     │                │───────────────>│                │
     │                │                │                │
     │                │ 4. Respuesta   │                │
     │                │ firmada        │                │
     │                │<───────────────│                │
     │                │                │                │
     │                │ 5. Descargar   │                │
     │                │ paquete        │                │
     │                │───────────────────────────────>│
     │                │                │                │
     │                │ 6. Respuesta   │                │
     │                │ (.tar.gz)      │                │
     │                │<───────────────────────────────│
     │                │                │                │
     │                │ 7. Calcular    │                │
     │                │ SHA-256        │                │
     │                │                │                │
     │                │ 8. Comparar    │                │
     │                │ con hash       │                │
     │                │ esperado       │                │
     │                │                │                │
     │                │ 9. Extraer     │                │
     │                │ en modulos-    │                │
     │                │ activos/       │                │
     │                │                │                │
     │                │ 10. Validar    │                │
     │                │ firma          │                │
     │                │ manifiesto    │                │
     │                │                │                │
     │                │ 11. Registrar  │                │
     │                │ en BD          │                │
     │                │                │                │
     │ 12. Respuesta  │                │                │
     │ exitosa        │                │                │
     │<───────────────│                │                │
```

### Pasos Detallados

1. **Admin solicita descarga**:

   - UI: `/modulos`.
   - Admin hace clic en "Descargar" junto al módulo deseado.
   - POST `/api/modulos/descargar` con `{ clave: "manufacturing" }`.

2. **Verificar módulo en licencia**:

   - Core decodifica JWT de licencia.
   - Verifica que `manufacturing` está en `modulos` del JWT.
   - Si no está, retorna error `MODULO_NO_AUTORIZADO`.

3. **Obtener URL de descarga**:

   - Consulta servidor de bootstrap para obtener URL del repositorio.
   - URL formato: `https://api.github.com/repos/cig-one/modulo-manufacturing/releases/latest`.

4. **Descargar paquete**:

   - GET a URL de descarga con token de GitHub (si es repositorio privado).
   - Descarga archivo `.tar.gz` a directorio temporal.

5. **Calcular SHA-256**:

   - Lee archivo descargado.
   - Calcula hash SHA-256.
   - Compara con `hashEsperado` de la licencia.
   - Si no coincide, elimina archivo temporal y retorna error `HASH_INVALIDO`.

6. **Extraer paquete**:

   - Crea directorio `modulos-activos/manufacturing/`.
   - Extrae `.tar.gz` en el directorio.
   - Elimina archivo temporal.

7. **Validar firma del manifiesto**:

   - Lee `manifiesto.json` del módulo extraído.
   - Valida firma criptográfica con clave pública embebida.
   - Si firma inválida, elimina directorio y retorna error `FIRMA_INVALIDA`.

8. **Registrar en base de datos**:

   Inserta/actualiza en tabla `ModuloInstalado`:

   ```json
   {
     "clave": "manufacturing",
     "nombre": "Manufacturing",
     "version": "1.2.0",
     "rutaInstalacion": "modulos-activos/manufacturing",
     "hashIntegridad": "sha256:a1b2c3d4e5f6...",
     "firmaValida": true,
     "activo": true
   }
   ```

9. **Recargar módulos en UI**:
   - UI recarga lista de módulos.
   - Módulo aparece como "Instalado".

### Post-condiciones

- Módulo descargado e instalado en `modulos-activos/<clave>/`.
- Hash de integridad verificado.
- Firma del manifiesto validada.
- Registro en tabla `ModuloInstalado`.
- Auditoría: Evento `MODULO_DESCARGADO` registrado.

---

## Cumplimiento Normativo

- ISO 9001:2015 §7.5: Trazabilidad de flujos críticos.
- NIST SP 800-53 AU-2: Registro de eventos en cada flujo.
- OWASP ASVS 4.1: Control de acceso en cada paso.
- OWASP ASVS 8.3: Verificación de integridad en descargas.
