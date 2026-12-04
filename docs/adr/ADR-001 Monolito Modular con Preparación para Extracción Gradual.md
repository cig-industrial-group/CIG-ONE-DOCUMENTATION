## 📜 ADR-001 : Monolito Modular con Preparación para Extracción Gradual

**Estado:** ACEPTADO (Inquebrantable)  
**Fecha:** 03 de Diciembre de 2026  

### 1\. Contexto

CIG ONE requiere una arquitectura que combine la simplicidad operativa de un monolito con la flexibilidad evolutiva de los microservicios. El sistema debe poder crecer desde una implementación centralizada hasta una arquitectura distribuida, sin reescrituras masivas, cuando el negocio lo justifique.

### 2\. Decisión Arquitectónica

Se adopta el patrón **Modular Monolith with Extraction Readiness**, regido por las siguientes reglas inquebrantables:

#### **Regla 1: Módulos Autocontenidos (Self-Contained)**

Cada módulo (CIG-IQC, CIG-MANUFACTURING, etc.) debe ser **internamente cohesivo y externamente aislado**. Contiene:

-   Su propia lógica de dominio.
-   Sus propias rutas/APIs.
-   Sus propios componentes de UI (si aplica).
-   Sus propias pruebas.
-   Sus propios contratos de eventos.

**Ningún módulo puede acceder a los internals de otro módulo.** Solo puede consumir su API pública (eventos y comandos).

#### **Regla 2: Comunicación Exclusiva por Eventos de Dominio**

Los módulos **NUNCA** se llaman directamente entre sí (prohibido `import` cruzado). Toda comunicación se realiza mediante:

-   **Eventos de Dominio** (para notificaciones asíncronas: "MaterialInspeccionado").
-   **Comandos** (para solicitudes síncronas validadas por CIG CORE: "SolicitarActualizacionDeStock").

Esto garantiza que, si mañana extraemos CIG-IQC a un microservicio, solo necesitamos reemplazar el bus de eventos en memoria por uno distribuido (RabbitMQ, Kafka, Redis Pub/Sub), sin tocar la lógica del módulo.

#### **Regla 3: Base de Datos Compartida con Propiedad Estricta**

Una sola base de datos PostgreSQL, pero cada módulo es **propietario exclusivo** de sus tablas. Las reglas son:

-   CIG-IQC solo puede escribir en sus tablas (`iqc_*`).
-   CIG-INVENTORY solo puede escribir en sus tablas (`inventory_*`).
-   Un módulo puede **leer** tablas de otro módulo, pero **nunca escribirlas directamente**.
-   Para modificar datos de otro módulo, debe emitir un comando a través de CIG CORE.

Esto garantiza que, si extraemos un módulo, podamos migrar sus tablas a una base de datos independiente sin afectar a los demás.

#### **Regla 4: CIG CORE como Capa de Infraestructura (No de Negocio)**

CIG CORE **NO contiene lógica de negocio específica**. Su responsabilidad es:

-   Autenticación y autorización.
-   Auditoría inmutable.
-   Bus de eventos de dominio.
-   Gobierno de datos (validación, folios, papelera).
-   Utilidades transversales (integridad numérica, sanitización).

CIG CORE no sabe qué es un "lote", una "orden de producción" o una "inspección". Eso es responsabilidad de los módulos.

#### **Regla 5: Preparación para Extracción (Extraction Readiness)**

Cada módulo debe ser diseñando como si fuera un futuro microservicio. Esto implica:

-   **Contratos explícitos:** Todo lo que un módulo expone al exterior debe estar definido en un archivo `contracts.ts` o similar, versionado.
-   **Estado propio:** Un módulo no debe depender de estado en memoria de otro módulo (ej. cachés compartidas).
-   **Configuración aislada:** Cada módulo debe poder tener su propia configuración (variables de entorno, secretos).
-   **Pruebas independientes:** Cada módulo debe poder ejecutarse y probarse de manera aislada (aunque hoy corra en el mismo proceso).

### 3\. Justificación

-   **Reduce el riesgo inicial:** Evita la complejidad prematura de los microservicios.
-   **Permite la evolución basada en evidencia:** Solo extraemos módulos cuando el negocio lo justifica.
-   **Mantiene la simplicidad operativa:** Un solo despliegue, una sola base de datos, un solo proceso.
-   **Preserva la inversión:** Si mañana necesitamos extraer CIG-IQC, el esfuerzo será mínimo porque el módulo ya fue diseñado para ser independiente.

### 4\. Consecuencias

-   **Positiva:** Despliegue simple, pruebas rápidas, bajo costo operativo.
-   **Positiva:** Extracción gradual sin reescrituras masivas.
-   **Riesgo:** Requiere disciplina estricta para mantener los límites entre módulos.
-   **Mitigación:** Reglas de Lint (ESLint con `import/no-restricted-paths`) que fallan el build si un módulo intenta acceder a los internals de otro.

### 5\. Mandatos para el Desarrollo

-   Prohibido `import` cruzado directo entre módulos de negocio.
-   Toda comunicación inter-módulo debe pasar por eventos de dominio o comandos.
-   Cada módulo debe tener un archivo `contracts.ts` que defina su API pública.
-   CIG CORE no puede contener lógica de negocio específica.
-   Cada módulo debe ser testeable de manera aislada.