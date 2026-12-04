# Aviso de Derechos de Autor

**Copyright © 2026 Emmanuel Caballero de la Rosa. Todos los derechos reservados.**

## Titular

| Campo | Detalle |
|---|---|
| **Titular** | Emmanuel Caballero de la Rosa |
| **Ubicación** | Tijuana, Baja California, México |
| **Contacto** | emmanuel@emmanuel-mx.com · caballeroemanuel966@gmail.com |

## Obra Protegida

**CIG ONE**, incluyendo:

- CIG CORE y los módulos CIG-MANUFACTURING, CIG-IQC, CIG-SUPPLY, CIG-INVENTORY, CIG-ENGINEERING y CIG-MAINTENANCE.
- Código fuente y código objeto.
- Arquitectura, ADRs, diseños, esquemas de base de datos y contratos.
- Documentación técnica y estratégica (visión, misión e información general).

## Condición de la Obra

Este software es **propietario y privado**. Su reproducción, distribución, modificación, uso o divulgación, total o parcial, está prohibida sin autorización previa, expresa y por escrito del Titular. Los términos completos están en el archivo [`LICENSE`](./LICENSE).

## Relación con CABALLERO INDUSTRIAL GROUP

**CABALLERO INDUSTRIAL GROUP** es la destinataria prevista del Software y una posible cesionaria de derechos. Hasta que se formalice un convenio escrito y firmado por ambas partes, **no existe cesión ni licencia a su favor**, y la titularidad permanece íntegramente con el Titular.

## Encabezado para Archivos de Código Fuente

Se recomienda incluir este encabezado en cada archivo fuente (`.ts`, `.tsx`, `.prisma`, etc.):

```ts
/**
 * CIG ONE
 * Copyright (c) 2026 Emmanuel Caballero de la Rosa. Todos los derechos reservados.
 * Software propietario y privado. Prohibida su reproducción, distribución o uso
 * sin autorización escrita del titular. Ver LICENSE.
 */
```

## Campo para `package.json`

```json
{
  "private": true,
  "license": "UNLICENSED",
  "author": "Emmanuel Caballero de la Rosa <emmanuel@emmanuel-mx.com>"
}
```

`"private": true` evita publicaciones accidentales en npm y `"UNLICENSED"` es el valor estándar para software sin licencia de uso concedida.
