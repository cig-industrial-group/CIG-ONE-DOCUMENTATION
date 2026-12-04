# TASK-004 — CIG CORE: Auditoría Inmutable y Registro Persistente de Eventos

> **Documento de tarea autónoma.** Todo lo necesario para ejecutar está aquí. Lo que no esté aquí **no se improvisa**: se pregunta o se reporta como bloqueo.

## 1. Identificación

| Campo | Valor |
|---|---|
| **Número de tarea** | TASK-004 |
| **Título** | CIG CORE: Auditoría inmutable con encadenamiento criptográfico y persistencia del registro de eventos |
| **Proyecto** | CIG ONE — CABALLERO INDUSTRIAL GROUP |
| **Titular** | Emmanuel Caballero de la Rosa |
| **Dependencias** | TASK-001, TASK-002 y TASK-003 completadas y verificadas |
| **Bloquea a** | TASK-005 (CIG CORE: identidad y autenticación) y todos los módulos de negocio |
| **Prioridad** | CRÍTICA — cumplimiento normativo y trazabilidad |
| **Documentos rectores** | `01-VISION.md`, `02-MISION.md`, `03-INFORMACION-GENERAL.md`, `COPYRIGHT.md`, `DEVELOPER.md`, ADR-001, ADR-002 |

## 2. Contexto

CIG ONE es un ecosistema empresarial industrial donde la **trazabilidad absoluta** es un requisito no negociable. La Misión del proyecto establece explícitamente:

> *"Integridad Absoluta: cada dato tiene una procedencia identificable y un historial inmutable. La tolerancia a la corrupción es prácticamente nula."*

Y la Visión exige:

> *"Cada material, cada lote, cada inspección y cada movimiento de inventario tendrá un registro auditable e inmutable."*

Esto no es opcional. Es el requisito que diferencia a CIG ONE de un ERP genérico. Para cumplir con ISO 27001 (A.8.15), NIST SP 800-53 (AU-2, AU-6, AU-9) y OWASP ASVS (V14), el sistema debe garantizar:

1. **Append-only:** los registros de auditoría solo se insertan, nunca se modifican ni eliminan.
2. **Encadenamiento criptográfico:** cada registro contiene el hash del anterior, formando una cadena que detecta cualquier alteración.
3. **Separación de privilegios:** ni siquiera un administrador con acceso total a la BD puede modificar los registros de auditoría sin que el sistema lo detecte.
4. **Persistencia del registro de eventos:** el registro en memoria de TASK-003 debe persistirse en BD para cumplir con requisitos de retención.

Esta tarea implementa el **sistema de auditoría inmutable** de CIG CORE, incluyendo:
- Tablas de auditoría con restricciones a nivel de BD.
- Encadenamiento criptográfico (hash chain) con SHA-256.
- Servicio de auditoría asíncrono (no bloquea el flujo principal).
- Persistencia del registro de eventos de TASK-003.
- API de consulta para auditoría (con filtros, paginación y verificación de integridad).

## 3. Visión

Que cada operación crítica en CIG ONE deje un rastro **inmutable, verificable y trazable** que sobreviva a cualquier intento de alteración, ya sea por error humano, negligencia o acción maliciosa, y que este rastro pueda ser verificado criptográficamente en cualquier momento.

## 4. Meta

Implementar un sistema de auditoría que garantice la **integridad histórica** de todas las operaciones críticas del sistema, cumpliendo con los requisitos de ISO 27001, NIST SP 800-53 y OWASP ASVS, sin degradar el rendimiento del sistema.

## 5. Objetivo

Implementar en `packages/core/src/infrastructure/audit/` y `packages/database/prisma/`:
- Tablas de auditoría con restricciones append-only (triggers SQL).
- Encadenamiento criptográfico (hash chain) con SHA-256.
- Servicio de auditoría asíncrono (no bloquea el flujo principal).
- Persistencia del registro de eventos de TASK-003.
- API de consulta para auditoría (con filtros, paginación y verificación de integridad).
- Pruebas unitarias y de integración.
- **Cero** lógica de negocio en CIG CORE (solo infraestructura).

## 6. Rol

**Arquitecto de Seguridad y Cumplimiento Sénior** con especialidad en sistemas de auditoría inmutables, criptografía aplicada y cumplimiento normativo (ISO 27001, NIST SP 800-53).

## 7. Misión

Diseñar e implementar un sistema de auditoría **inmutable, verificable criptográficamente y resiliente**, de modo que cualquier alteración de registros históricos sea detectable y que el sistema cumpla con los requisitos de trazabilidad de ISO 27001 y NIST SP 800-53.

## 8. Entorno de ejecución

| Recurso | Valor |
|---|---|
| SO | Linux |
| RAM | 4 GB |
| Privilegios | Sin `sudo` |
| Dependencia de TASK-001 | Monorepo funcional, PostgreSQL portable corriendo |
| Dependencia de TASK-002 | Núcleo de integridad numérica funcional |
| Dependencia de TASK-003 | Bus de eventos funcional |
| Herramientas disponibles | `node`, `pnpm`, `vitest`, `prisma` |

**Presupuesto de recursos adicional:** Las operaciones de auditoría deben ser asíncronas y no bloquear el flujo principal. El encadenamiento criptográfico añade overhead de CPU (SHA-256), pero debe ser mínimo (<10ms por registro). Las consultas de auditoría deben estar optimizadas con índices.

## 9. Archivos involucrados (estructura exacta a generar)

```text
packages/database/
├── prisma/
│   ├── schema.prisma                           # añade modelos de auditoría
│   └── migrations/
│       └── 0002_audit_system/
│           ├── migration.sql                   # tablas, triggers, índices
│           └── README.md                       # documentación de la migración

packages/core/
├── src/
│   ├── infrastructure/
│   │   ├── audit/
│   │   │   ├── audit-service.interface.ts      # interfaz abstracta
│   │   │   ├── audit-service.ts                # implementación con hash chain
│   │   │   ├── audit-entry.ts                  # tipos y validación de entradas
│   │   │   ├── hash-chain.ts                   # encadenamiento criptográfico
│   │   │   ├── audit-query.ts                  # API de consulta
│   │   │   ├── integrity-verifier.ts           # verificación de integridad
│   │   │   ├── errors/
│   │   │   │   ├── audit-integrity-error.ts
│   │   │   │   └── audit-write-error.ts
│   │   │   └── __tests__/
│   │   │       ├── audit-service.spec.ts
│   │   │       ├── hash-chain.spec.ts
│   │   │       ├── integrity-verifier.spec.ts
│   │   │       └── integration.spec.ts         # prueba con BD real
│   │   └── events/
│   │       └── event-registry-persistent.ts    # persistencia del registro de eventos
│   └── index.ts                                # exporta el servicio de auditoría

tools/
├── verify-audit-integrity.sh                   # script para verificar integridad de la cadena
└── README.md                                   # documentación de uso
```

**Prohibido crear en esta tarea:** módulos de negocio, lógica de dominio, endpoints HTTP, componentes UI, autenticación (va en TASK-005).

## 10. Estándares aplicables

| Marco | Aplicación concreta |
|---|---|
| **ISO/IEC 27001:2022 — A.8.15** | Logging: eventos de seguridad registrados de manera inmutable |
| **NIST SP 800-53 — AU-2** | Event logging: eventos auditables definidos y registrados |
| **NIST SP 800-53 — AU-6** | Audit review, analysis, and reporting: capacidad de consulta y análisis |
| **NIST SP 800-53 — AU-9** | Protection of audit information: protección contra modificación o eliminación |
| **OWASP ASVS v4 — V14** | Configuration: configuración segura y validación de integridad |
| **ADR-001 — Regla 4** | CIG CORE como infraestructura (no lógica de negocio) |
| **ADR-002** | Uso de PostgreSQL para integridad y trazabilidad |

## 11. Prohibiciones (violación = tarea rechazada)

**Integridad**
1. 🚫 `UPDATE` o `DELETE` en tablas de auditoría. Solo `INSERT`.
2. 🚫 Triggers que permitan modificar o eliminar registros de auditoría.
3. 🚫 Encadenamiento criptográfico opcional. Debe ser obligatorio.
4. 🚫 Verificación de integridad opcional. Debe estar disponible y documentada.

**Rendimiento**
5. 🚫 Auditoría sincrónica que bloquee el flujo principal. Debe ser asíncrona.
6. 🚫 Consultas de auditoría sin índices optimizados.
7. 🚫 Encadenamiento criptográfico que añada >10ms de overhead por registro.

**Seguridad**
8. 🚫 Logs con secretos (contraseñas, tokens, claves).
9. 🚫 Auditoría que pueda ser desactivada por configuración.
10. 🚫 Acceso a registros de auditoría sin autenticación y autorización (se implementará en TASK-005, pero la estructura debe estar preparada).

**Arquitectura**
11. 🚫 Lógica de negocio en CIG CORE. Solo infraestructura.
12. 🚫 Dependencias circulares entre paquetes.
13. 🚫 Importar `@prisma/client` en `src/domain/` (solo en `src/infrastructure/`).

**Pruebas**
14. 🚫 Pruebas que no fallen ante violaciones. Cada regla debe tener prueba positiva y negativa.
15. 🚫 Cobertura < 100% en ramas críticas (escritura, verificación, consulta).

## 12. Alcance

**Dentro:** tablas de auditoría, triggers append-only, encadenamiento criptográfico, servicio de auditoría asíncrono, persistencia del registro de eventos, API de consulta, verificación de integridad, pruebas unitarias y de integración.

**Fuera:** autenticación y autorización (TASK-005), módulos de negocio, lógica de dominio, endpoints HTTP, componentes UI, rotación de logs (tarea posterior).

## 13. Cómo debe trabajar

### Fase 0 — Reconocimiento y contrato con TASK-001, TASK-002 y TASK-003
1. Verificar que `pnpm verify` de TASK-001, TASK-002 y TASK-003 está en verde.
2. Confirmar que PostgreSQL portable está corriendo y accesible.
3. Documentar en `docs/EVIDENCIA-TASK-004.md` §1 la estrategia de encadenamiento criptográfico (SHA-256, algoritmo de hash, estructura de la cadena).

### Fase 1 — Modelo de datos de auditoría
4. Añadir al `schema.prisma`:
   ```prisma
   model AuditEntry {
     id              String   @id @default(cuid())
     timestamp       DateTime @default(now()) @db.Timestamptz
     actor           String   // userId o "system"
     action          String   // "CREATE", "UPDATE", "DELETE", "LOGIN", etc.
     entityType      String   // "User", "Product", "Movement", etc.
     entityId        String   // ID de la entidad afectada
     before          Json?    // estado anterior (JSONB)
     after           Json?    // estado posterior (JSONB)
     metadata        Json     // IP, userAgent, correlationId, etc.
     previousHash    String?  // hash del registro anterior
     hash            String   @unique // hash de este registro
     createdAt       DateTime @default(now()) @db.Timestamptz

     @@index([timestamp])
     @@index([actor])
     @@index([entityType, entityId])
     @@index([action])
   }

   model EventRegistry {
     id              String   @id @default(cuid())
     eventType       String
     payload         Json
     metadata        Json
     publishedAt     DateTime @default(now()) @db.Timestamptz
     subscriberCount Int

     @@index([eventType])
     @@index([publishedAt])
   }
   ```

### Fase 2 — Migración con triggers append-only
5. Crear `migrations/0002_audit_system/migration.sql`:
   - Crear tablas `AuditEntry` y `EventRegistry`.
   - Crear índices.
   - Crear triggers que **rechacen** `UPDATE` y `DELETE` en `AuditEntry`:
     ```sql
     CREATE OR REPLACE FUNCTION prevent_audit_modification()
     RETURNS TRIGGER AS $$
     BEGIN
       RAISE EXCEPTION 'Audit entries are immutable. UPDATE and DELETE are not allowed.';
     END;
     $$ LANGUAGE plpgsql;

     CREATE TRIGGER prevent_audit_update
     BEFORE UPDATE ON "AuditEntry"
     FOR EACH ROW
     EXECUTE FUNCTION prevent_audit_modification();

     CREATE TRIGGER prevent_audit_delete
     BEFORE DELETE ON "AuditEntry"
     FOR EACH ROW
     EXECUTE FUNCTION prevent_audit_modification();
     ```
   - Documentar la migración en `README.md`.

### Fase 3 — Encadenamiento criptográfico
6. Implementar `packages/core/src/infrastructure/audit/hash-chain.ts`:
   - Función `computeHash(entry: AuditEntry, previousHash: string | null): string`:
     - Concatenar: `previousHash + timestamp + actor + action + entityType + entityId + JSON.stringify(before) + JSON.stringify(after) + JSON.stringify(metadata)`.
     - Calcular SHA-256 con `crypto.createHash('sha256')`.
     - Devolver el hash en formato hexadecimal.
   - Función `verifyChain(entries: AuditEntry[]): boolean`:
     - Recorrer la cadena y verificar que cada hash coincide con el calculado.
     - Devolver `true` si la cadena es válida, `false` si hay alteración.

### Fase 4 — Servicio de auditoría
7. Implementar `packages/core/src/infrastructure/audit/audit-service.ts`:
   - Método `log(entry: AuditEntryInput): Promise<void>`:
     - Obtener el último hash de la cadena (consulta a BD).
     - Calcular el hash del nuevo registro.
     - Insertar el registro en BD (asíncrono, no bloquea).
     - Si la inserción falla, lanzar `AuditWriteError`.
   - Método `verifyIntegrity(): Promise<{ valid: boolean; brokenAt?: string }>`:
     - Cargar toda la cadena (o un rango).
     - Verificar con `verifyChain`.
     - Devolver el resultado.
   - El servicio debe ser **asíncrono** y no bloquear el flujo principal. Usar una cola interna o un worker en background.

### Fase 5 — Persistencia del registro de eventos
8. Implementar `packages/core/src/infrastructure/events/event-registry-persistent.ts`:
   - Adaptador que persiste el registro de eventos de TASK-003 en la tabla `EventRegistry`.
   - Método `persist(event: BaseEvent, subscriberCount: number): Promise<void>`.
   - Integrar con el bus de eventos de TASK-003 (inyección de dependencias).

### Fase 6 — API de consulta
9. Implementar `packages/core/src/infrastructure/audit/audit-query.ts`:
   - Método `query(filters: AuditQueryFilters): Promise<AuditEntry[]>`:
     - Filtros: `actor`, `action`, `entityType`, `entityId`, `timestampFrom`, `timestampTo`.
     - Paginación: `limit`, `offset`.
     - Ordenamiento: `timestamp DESC` por omisión.
   - Método `getById(id: string): Promise<AuditEntry | null>`.
   - Método `getChain(from?: string, to?: string): Promise<AuditEntry[]>`:
     - Devuelve la cadena completa o un rango.
     - Útil para verificación de integridad.

### Fase 7 — Verificación de integridad
10. Implementar `packages/core/src/infrastructure/audit/integrity-verifier.ts`:
    - Método `verify(from?: string, to?: string): Promise<IntegrityReport>`:
      - Cargar la cadena.
      - Verificar con `verifyChain`.
      - Devolver un reporte: `valid`, `brokenAt`, `totalEntries`, `verifiedAt`.
    - Script `tools/verify-audit-integrity.sh`:
      - Ejecuta la verificación y reporta el resultado.
      - Útil para auditorías externas.

### Fase 8 — Errores de dominio
11. Implementar `AuditIntegrityError` y `AuditWriteError` en `packages/core/src/infrastructure/audit/errors/`:
    - `AuditIntegrityError`: lanzado cuando se detecta una alteración en la cadena.
    - `AuditWriteError`: lanzado cuando falla la inserción de un registro.
    - Ambos deben heredar de `DomainError` de TASK-002.

### Fase 9 — Pruebas unitarias
12. `audit-service.spec.ts`:
    - Registro de entrada válida → pasa.
    - Registro con hash incorrecto → lanza `AuditWriteError`.
    - Verificación de integridad con cadena válida → devuelve `valid: true`.
    - Verificación de integridad con cadena alterada → devuelve `valid: false` y `brokenAt`.
    - Consulta con filtros → devuelve resultados correctos.
    - Paginación → funciona correctamente.

13. `hash-chain.spec.ts`:
    - Cálculo de hash → devuelve hash SHA-256 correcto.
    - Verificación de cadena válida → devuelve `true`.
    - Verificación de cadena alterada → devuelve `false`.

14. `integrity-verifier.spec.ts`:
    - Verificación de cadena completa → reporte correcto.
    - Verificación de rango → reporte correcto.
    - Detección de alteración → `brokenAt` correcto.

### Fase 10 — Pruebas de integración
15. `integration.spec.ts`:
    - Conectar al PostgreSQL portable de TASK-001.
    - Insertar varios registros de auditoría.
    - Intentar `UPDATE` → lanza excepción (trigger).
    - Intentar `DELETE` → lanza excepción (trigger).
    - Verificar integridad de la cadena → `valid: true`.
    - Alterar un registro directamente en BD (bypass de la app) → verificación detecta alteración.
    - Persistir eventos del bus de TASK-003 → se guardan en `EventRegistry`.

### Fase 11 — API pública del paquete
16. `packages/core/src/index.ts` exporta:
    - `AuditService` (interfaz)
    - `AuditServiceImpl` (implementación)
    - `AuditEntry` (tipo)
    - `AuditQueryFilters` (tipo)
    - `IntegrityReport` (tipo)
    - `AuditIntegrityError`, `AuditWriteError` (errores)
    - Factory function `createAuditService(prisma: PrismaClient): AuditService`.

### Fase 12 — Integración con TASK-001, TASK-002 y TASK-003
17. Verificar que el servicio de auditoría no rompe `pnpm verify` de TASK-001.
18. Verificar que el servicio no usa Objetos de Valor de TASK-002 (no debe haber dependencias circulares).
19. Verificar que el servicio se integra con el bus de eventos de TASK-003.
20. Documentar en `docs/EVIDENCIA-TASK-004.md` §2 que el servicio es independiente del núcleo numérico y del bus de eventos.

### Fase 13 — Verificación y empaquetado
21. Ejecutar `pnpm verify` en la raíz: debe pasar.
22. Ejecutar `pnpm --filter @cig/core test:coverage`: debe reportar ≥ 100% en ramas críticas.
23. Ejecutar `tools/verify-audit-integrity.sh`: debe reportar `valid: true`.
24. Actualizar `docs/EVIDENCIA-TASK-004.md` con salidas reales de todos los comandos.
25. Generar `CIG-ONE-TASK-004.zip` excluyendo `node_modules`, `tools/postgres`, `tools/pgdata`, `.env`, `coverage/`.

## 14. Entregables en `.zip`

**Archivo:** `CIG-ONE-TASK-004.zip`

| # | Entregable | Criterio |
|---|---|---|
| 1 | Modelo de datos de auditoría | Tablas, índices, triggers |
| 2 | Migración `0002_audit_system` | Aplicada y verificada |
| 3 | Encadenamiento criptográfico | SHA-256, hash chain |
| 4 | Servicio de auditoría asíncrono | No bloquea el flujo principal |
| 5 | Persistencia del registro de eventos | Integrado con TASK-003 |
| 6 | API de consulta | Filtros, paginación, verificación |
| 7 | Verificación de integridad | Detección de alteraciones |
| 8 | Pruebas unitarias | 100% cobertura en ramas críticas |
| 9 | Pruebas de integración | Con BD real, triggers verificadas |
| 10 | Script `verify-audit-integrity.sh` | Funcional y documentado |
| 11 | API pública en `packages/core/src/index.ts` | Solo lo listado en §16 |
| 12 | `docs/EVIDENCIA-TASK-004.md` | Salidas reales de comandos |
| 13 | `INFORME-FINAL.md` | Qué se hizo, desviaciones, bloqueos |
| 14 | Encabezados de copyright | En el 100% de archivos fuente |

## 15. Criterios de aceptación (Definition of Done)

Cada punto se demuestra con salida de comando en `EVIDENCIA-TASK-004.md`. **Sin evidencia, no está hecho.**

- [ ] `pnpm --filter @cig/core test` termina en 0.
- [ ] `pnpm --filter @cig/core test:coverage` reporta ≥ 100% en ramas críticas.
- [ ] Intentar `UPDATE` en `AuditEntry` lanza excepción (trigger).
- [ ] Intentar `DELETE` en `AuditEntry` lanza excepción (trigger).
- [ ] Verificación de integridad con cadena válida → `valid: true`.
- [ ] Verificación de integridad con cadena alterada → `valid: false` y `brokenAt`.
- [ ] El servicio de auditoría es asíncrono (no bloquea el flujo principal).
- [ ] El registro de eventos de TASK-003 se persiste en `EventRegistry`.
- [ ] `tools/verify-audit-integrity.sh` reporta `valid: true`.
- [ ] `pnpm verify` en la raíz sigue en verde (TASK-001, TASK-002 y TASK-003 no se rompieron).
- [ ] `dependency-cruiser` no reporta nuevas violaciones.
- [ ] `gitleaks` sin hallazgos.
- [ ] El ZIP se extrae en directorio limpio y todas las pruebas pasan.

## 16. Qué NO debe hacer (conducta)

- **No improvisar lógica de negocio.** El servicio de auditoría es infraestructura pura.
- **No relajar una prohibición porque "es más cómodo".** La prohibición es el entregable.
- **No añadir métodos de conveniencia no especificados** (ej. `bulkInsert`, `exportToCSV`). Cada método público debe estar justificado en esta tarea.
- **No tocar TASK-001, TASK-002 ni TASK-003.** Si algo estorba, se reporta; no se modifica.
- **No simular éxito.** Prohibido `|| true`, `--force`, `--no-verify`, o desactivar reglas.
- **No ocultar errores.** Un fallo documentado vale más que un éxito falso.
- **No implementar autenticación o autorización.** Eso va en TASK-005.

## 17. Protocolo de bloqueo

Si algo es inviable:
1. Detener esa fase.
2. Registrar en `INFORME-FINAL.md`: qué se intentó, comando exacto, error literal, causa raíz, impacto, **alternativa propuesta**.
3. Continuar con fases independientes.
4. Marcar la tarea como **PARCIAL — BLOQUEADA**, nunca como completada.

## 18. Trazabilidad

| Requisito | Control que lo garantiza | Evidencia |
|---|---|---|
| ISO 27001 A.8.15 — logging | Tablas append-only + triggers | Pruebas de integración |
| NIST AU-2 — event logging | `AuditEntry` y `EventRegistry` | Pruebas de escritura |
| NIST AU-6 — audit review | API de consulta | Pruebas de consulta |
| NIST AU-9 — protection | Triggers + hash chain | Pruebas de integridad |
| ADR-001 R4 — CORE sin negocio | Solo infraestructura | `grep` de imports |
| ADR-002 — PostgreSQL | Uso de triggers y JSONB | Migración |

---

**Fin de TASK-004.**

---

**Nota importante:** La auditoría inmutable es el **cimiento de la trazabilidad** en CIG ONE. Sin ella, no hay forma de garantizar que los registros históricos no han sido alterados. Con ella, el sistema cumple con los requisitos más estrictos de ISO 27001 y NIST SP 800-53.

