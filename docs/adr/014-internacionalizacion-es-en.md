# ADR-014: Internacionalización Bilingüe (ES/EN)

## Estado

**✅Aceptado (2026-12-04)**

## Contexto

CIG ONE debe soportar al menos dos idiomas: Español (ES) e Inglés (EN), para cumplir con los requisitos de clientes internacionales y operaciones en México y Estados Unidos.

## Decisión

Implementar **internacionalización bilingüe** con las siguientes características:

### Diccionario de Traducciones

- Archivo `src/modulos/compartidos/idioma/diccionario.ts` con estructura:

```typescript
export const diccionario = {
  es: {
    'comun.guardar': 'Guardar',
    'comun.cancelar': 'Cancelar',
    // ...
  },
  en: {
    'comun.guardar': 'Save',
    'comun.cancelar': 'Cancel',
    // ...
  },
};
```

### Hook de Idioma

- Hook `useIdioma()` que retorna la función `t(clave)` para traducir textos.
- El idioma se almacena en el perfil del usuario y se persiste en la base de datos.

### Textos Hardcodeados

- **Prohibido:** Textos hardcodeados en la UI.
- **Obligatorio:** Todos los textos visibles deben pasar por el diccionario de traducciones.

## Consecuencias

### Positivas

- **Soporte multilingüe:** El sistema puede usarse en español e inglés.
- **Mantenibilidad:** Centralización de textos en un diccionario facilita cambios y traducciones.

### Negativas

- **Complejidad adicional:** Requiere mantener dos versiones de cada texto.
- **Mitigación:** Automatización de validación (script que verifica que todas las claves existen en ambos idiomas).

## Riesgos

- **Textos no traducidos:** Si se agrega una nueva clave al diccionario pero se olvida traducirla, se muestra la clave cruda.
- **Mitigación:** Script de validación en CI/CD que detecta claves faltantes.

## Cumplimiento Normativo

- **ISO 9001:2015 §7.5:** Documentación en idiomas relevantes para los usuarios.
- **Accesibilidad:** Soporte de idiomas mejora la accesibilidad del sistema.

## Alternativas Consideradas y Rechazadas

1. **Solo español:** Rechazado porque limita el mercado potencial.
2. **Soporte de múltiples idiomas (más de 2):** Rechazado por complejidad excesiva en esta fase inicial. Puede agregarse en el futuro.
3. **Traducción automática (Google Translate):** Rechazado porque no garantiza calidad y puede introducir errores.
