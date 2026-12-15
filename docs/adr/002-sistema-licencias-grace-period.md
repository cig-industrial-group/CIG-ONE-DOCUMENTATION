# ADR-002: Sistema de Licencias con Validación Online y Grace Period de 72h

## Estado

**✅ Aceptado (2026-12-04)**

## Contexto

El modelo de negocio de CIG ONE exige validación de licencias para controlar el acceso a módulos. Sin embargo, una validación 100% online estricta (donde el sistema se bloquea si no puede contactar al servidor de licencias) introduce un riesgo operativo crítico:

- Si el servidor de licencias está en mantenimiento, el sistema del cliente se bloquea.
- Si el cliente tiene problemas de conectividad a internet (común en plantas industriales remotas), el sistema se bloquea.
- Esto viola los Acuerdos de Nivel de Servicio (SLA) de disponibilidad y genera insatisfacción del cliente.

Por otro lado, una validación 100% offline (licencia embebida sin validación periódica) elimina el control del proveedor sobre la licencia (no puede revocarla si el cliente incumple el contrato).

## Decisión

Implementar un sistema de **validación online con Grace Period (Período de Gracia) de 72 horas**:

### Flujo de Validación

1. **Validación periódica**: El Core valida la licencia contra el servidor central cada 24 horas (configurable).
2. **Éxito**: Si la validación es exitosa, se actualiza `ultimaValidacionExitosa` y el sistema opera normalmente.
3. **Fallo por error de red**: Si la validación falla por error de red (timeout, DNS, etc.):
   - El sistema verifica si han pasado menos de 72 horas desde la última validación exitosa.
   - Si es así, el sistema continúa operando normalmente usando la licencia en caché local.
   - Si han pasado más de 72 horas, el sistema entra en **Modo de Solo Lectura** (bloquea escrituras, permite consultas y exportación de datos).
4. **Revocación explícita**: Si el servidor responde con un código de revocación (ej: `LICENCIA_REVOCADA`), el bloqueo es inmediato, sin importar el grace period.

### Almacenamiento de Licencia en Caché

- La licencia se almacena en la tabla `Licencia` con el JWT completo firmado (`jwtFirmado`).
- El JWT contiene: `clave`, `empresa`, `tipo`, `modulos`, `fechaInicio`, `fechaExpiracion`, `fingerprint`.
- El `fingerprint` es un hash único de la instalación (hostname + MAC address + ID de instalación) que previene la copia de la licencia a otro servidor.

### Modo de Solo Lectura

- El sistema permite operaciones de lectura (consultas, exportación de datos, generación de reportes).
- Bloquea operaciones de escritura (creación, modificación, eliminación de datos transaccionales).
- Muestra un mensaje claro al usuario: "Licencia no validada. Sistema en modo de solo lectura. Contacte a soporte."

## Consecuencias

### Positivas

- **Alta disponibilidad operativa**: El cliente puede operar aunque el servidor de licencias esté caído o haya problemas de red temporales.
- **Control del proveedor**: El proveedor puede revocar licencias en tiempo real (efecto inmediato en la siguiente validación).
- **Prevención de copia de licencias**: El `fingerprint` vincula la licencia a una instalación específica.

### Negativas

- **Complejidad adicional**: Requiere lógica de grace period y modo de solo lectura.
- **Dependencia de reloj del sistema**: Si el cliente manipula el reloj del sistema operativo, podría extender el grace period.
  - **Mitigación**: Validar contra un servidor NTP confiable o registrar la hora de validación en el servidor (no solo en el cliente).

### Riesgos

- **Manipulación del reloj del sistema**: Un administrador malintencionado podría retroceder el reloj para extender el grace period.
  - **Mitigación**: El servidor de licencias registra la hora de cada validación. Si detecta que el cliente está enviando validaciones con timestamps inconsistentes, puede marcar la licencia como sospechosa.
- **Modo de solo lectura prolongado**: Si el servidor de licencias está caído por más de 72 horas, el cliente entra en modo de solo lectura.
  - **Mitigación**: El proveedor debe garantizar un SLA de disponibilidad del servidor de licencias (ej: 99.9%).

## Cumplimiento Normativo

- **NIST SP 800-53 SC-28**: Protección de la información en reposo (licencia en caché firmada criptográficamente).
- **ISO/IEC 27001 A.8.15**: Control de integridad del software (validación de licencia).
- **OWASP ASVS 4.2**: Autenticación y gestión de sesiones (validación de licencia como parte de la autenticación del sistema).

## Alternativas Consideradas y Rechazadas

1. **Validación 100% online estricta**: Rechazado porque bloquea la operación del cliente ante problemas de red ajenos al sistema.
2. **Validación 100% offline (licencia embebida)**: Rechazado porque elimina el control del proveedor sobre la licencia (no puede revocarla).
3. **Grace period indefinido**: Rechazado porque elimina el incentivo del cliente para mantener la conectividad y pagar la licencia.
