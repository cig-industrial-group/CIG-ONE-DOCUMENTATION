# ADR-015: Estrategia de Pruebas (Unitarias, E2E, Seguridad)

## Estado

**✅ Aceptado (2026-12-04)**

## Contexto

CIG ONE requiere una estrategia de pruebas que garantice:

- **Calidad del código**: Prevención de regresiones y bugs.
- **Seguridad**: Detección de vulnerabilidades antes de desplegar a producción.
- **Cumplimiento normativo**: Validación de que el sistema cumple con ISO 27001, NIST 800-53 y OWASP ASVS.

## Decisión

Implementar una **estrategia de pruebas en tres niveles**:

### 1. Pruebas Unitarias

- **Herramienta**: Vitest.
- **Cobertura**: Lógica de negocio en `src/modulos/*/servicios/nucleo.ts` y utilidades en `src/lib/`.
- **Cobertura mínima**: 80% en lógica crítica (autenticación, licencias, folios monotónicos).

### 2. Pruebas End-to-End (E2E)

- **Herramienta**: Scripts en Python (`scripts/test-*.py`) que simulan flujos completos contra la API real.
- **Cobertura**: Flujos críticos (login, cambio de contraseña, activación de licencia, descarga de módulo).
- **Ejecución**: En CI/CD antes de cada despliegue a producción.

### 3. Pruebas de Seguridad

- **Herramientas**: OWASP ZAP (escaneo automático), revisión manual de código.
- **Cobertura**: Inyección SQL, XSS, CSRF, escalada de privilegios, fuerza bruta.
- **Frecuencia**: Antes de cada release mayor y trimestralmente.

## Consecuencias

### Positivas

- **Calidad garantizada**: Detección temprana de bugs y vulnerabilidades.
- **Cumplimiento normativo**: Evidencia de pruebas para auditorías.
- **Confianza del cliente**: Sistema probado y seguro.

### Negativas

- **Tiempo de desarrollo**: Escribir pruebas añade tiempo al desarrollo.
  - **Mitigación**: Automatización de pruebas en CI/CD para reducir tiempo de ejecución.

### Riesgos

- **Falsos positivos/negativos**: Las pruebas automáticas pueden pasar aunque haya bugs, o fallar aunque no haya bugs.
  - **Mitigación**: Revisión manual de código y pruebas exploratorias complementarias.

## Cumplimiento Normativo

- **ISO/IEC 27001 A.8.29**: Registro de eventos de seguridad (pruebas de seguridad).
- **NIST SP 800-53 SI-7**: Protección de la integridad del software (pruebas unitarias y E2E).
- **OWASP ASVS**: Cumplimiento de todos los requisitos de seguridad verificables mediante pruebas.

## Alternativas Consideradas y Rechazadas

1. **Solo pruebas manuales**: Rechazado porque no escala y es propenso a errores humanos.
2. **Solo pruebas unitarias**: Rechazado porque no valida flujos completos ni interacciones entre componentes.
3. **Sin pruebas de seguridad**: Rechazado porque viola requisitos de cumplimiento normativo y expone al sistema a vulnerabilidades.
