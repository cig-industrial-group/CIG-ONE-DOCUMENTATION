# ADR-011: Setup Inicial con Usuario por Defecto y Cambio Obligatorio de Contraseña

## Estado

**✅Aceptado (2026-12-04)**

## Contexto

Al instalar CIG ONE en un servidor del cliente, se requiere un usuario administrador inicial para configurar el sistema. Sin embargo:

- Hardcodear un usuario admin con contraseña fija es un riesgo de seguridad (cualquiera que conozca la contraseña puede acceder).
- Generar un usuario admin sin contraseña requiere un flujo de recuperación de contraseña, lo cual es complejo y poco intuitivo.

## Decisión

Implementar un **setup inicial con usuario por defecto y cambio obligatorio de contraseña** con las siguientes características:

### Flujo de Instalación

1. El script `setup.sh` crea un usuario `admin@cig.local` con rol `ADMIN_SISTEMA`.
2. El script genera una contraseña aleatoria de 144 bits (usando `openssl rand -base64 18`).
3. El script muestra la contraseña **UNA VEZ** en consola con una advertencia clara:

```text
═══════════════════════════════════════════════════════
⚠️ GUARDE ESTA CONTRASEÑA. NO SE MOSTRARÁ NUEVAMENTE.
Usuario: admin@cig.local
Contraseña: xK9#mP2$vL5@nQ8...
═══════════════════════════════════════════════════════
```

4. El script también guarda la contraseña en un archivo `DATA_DIR/credenciales-iniciales.txt` con permisos `600` (solo lectura para el propietario).
5. El usuario tiene el flag `debeCambiarPassword = true`.

### Primer Inicio de Sesión

1. El usuario inicia sesión con la contraseña proporcionada.
2. El sistema detecta `debeCambiarPassword = true` y redirige a una pantalla de cambio de contraseña.
3. El usuario establece una nueva contraseña (debe cumplir políticas de complejidad: mínimo 12 caracteres, mayúsculas, números, símbolos).
4. Al cambiar la contraseña:
   - Se actualiza `passwordCambiadaEn` (revoca sesiones anteriores).
   - Se limpia el flag `debeCambiarPassword`.
   - Se elimina el archivo `credenciales-iniciales.txt`.

## Consecuencias

### Positivas

- **Seguridad:** La contraseña inicial es aleatoria y de alta entropía.
- **Usabilidad:** El usuario recibe la contraseña de forma clara y debe cambiarla inmediatamente.
- **Trazabilidad:** El cambio de contraseña queda auditado.

### Negativas

- **Complejidad del script de instalación:** Requiere generación de contraseña aleatoria y manejo de archivos.
  - **Mitigación:** El script está automatizado y probado.

## Riesgos

- **Exposición de la contraseña inicial:** Si alguien intercepta la contraseña antes de que el administrador la cambie, puede acceder al sistema.
  - **Mitigación:** La contraseña se muestra solo en consola local (no se envía por red) y el archivo tiene permisos restrictivos.

## Cumplimiento Normativo

- **OWASP ASVS 3.3.1:** Cambio obligatorio de credenciales iniciales.
- **NIST SP 800-63B §7.1:** Revocación de sesiones al cambiar credenciales.
- **ISO/IEC 27001 A.8.15:** Protección de credenciales de autenticación.

## Alternativas Consideradas y Rechazadas

1. **Usuario admin con contraseña hardcodeada:** Rechazado por riesgo de seguridad.
2. **Usuario admin sin contraseña (flujo de recuperación):** Rechazado por complejidad y poca intuitividad.
3. **Generación de usuario admin en el primer arranque (wizard):** Rechazado porque requiere que el primer usuario tenga conocimientos técnicos para configurar el sistema.
