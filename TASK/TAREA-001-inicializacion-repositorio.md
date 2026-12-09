# 📝 TAREA-001: Inicialización del Repositorio y Configuración Base

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Visión**: Ecosistema empresarial modular para manufactura industrial (Core + Módulos Descargables).
- **Modelo**: On-premise, licenciamiento por módulos, validación online con grace period de 72h.
- **Stack Tecnológico (ADR-013)**: Next.js 16 (App Router), React 19, TypeScript (Estricto), Prisma (Latest), PostgreSQL 16+, Tailwind CSS 4, shadcn/ui, Bun (Runtime y Package Manager).

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Reproducibilidad**: El entorno debe levantarse idéntico en cualquier máquina con un solo comando.
2. **Fail-Fast**: Cualquier error de linting, tipado o configuración debe bloquear el commit o el build.
3. **Seguridad desde el Diseño**: Configuraciones por defecto seguras (ej: `strict: true` en TS).

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Usar versiones con `^` o `~` en dependencias críticas de seguridad o build (usar versiones exactas o lockfile estricto).
- 🚫 Hardcodear URLs de bootstrap, licencias o claves públicas en el código fuente.
- 🚫 Permitir commits que no pasen las verificaciones de Husky + lint-staged.
- 🚫 Usar `any` en TypeScript. Todo debe ser tipado estrictamente.

## 🎯 MISIÓN
Inicializar el repositorio con las herramientas de calidad, formateo, seguridad y control de versiones. Crear el archivo `.env.example` con las variables exactas requeridas por los ESPECs del Core.

## 📁 ARCHIVOS ESPERADOS
```text
/
├── package.json
├── bun.lock
├── tsconfig.json
├── next.config.ts
├── .env.example
├── .eslintrc.json
├── .prettierrc
├── commitlint.config.js
├── lint-staged.config.js
├── .husky/
│   ├── pre-commit
│   └── commit-msg
└── README.md
```

## 📋 IMPLEMENTACIÓN DETALLADA
**`.env.example`** (Debe contener exactamente estas variables basadas en ESPEC-001, 005, 006):
```env
# Base de Datos (ESPEC-001)
DATABASE_URL="postgresql://user:password@localhost:5432/cig_one_core"

# Autenticación (ADR-007, ESPEC-001)
JWT_SECRET="tu_secreto_jwt_de_al_menos_32_caracteres"

# Bootstrap Remoto (ADR-003, ESPEC-005)
BOOTSTRAP_REMOTE_URL="https://bootstrap.cig-one.local/config"
CLAVE_PUBLICA_BOOTSTRAP="-----BEGIN PUBLIC KEY-----\n...\n-----END PUBLIC KEY-----"

# Módulos (ADR-001, ESPEC-007)
CLAVE_PUBLICA_MODULOS="-----BEGIN PUBLIC KEY-----\n...\n-----END PUBLIC KEY-----"

# Licencias (ADR-002, ESPEC-006)
LICENSE_VALIDATION_URL="https://license.cig-one.local/validate"
INSTANCE_FINGERPRINT="hash-unico-de-esta-instancia"
```

**`lint-staged.config.js`**:
```javascript
export default {
  '*.{ts,tsx}': ['eslint --fix', 'prettier --write'],
  '*.{json,md}': ['prettier --write'],
};
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ `bun install` ejecuta sin warnings de dependencias huérfanas o conflictos de peer.
2. ✅ `bun run lint` y `bun run format` están configurados y funcionan.
3. ✅ Un commit de prueba con un error de linting es **rechazado** por el hook `pre-commit`.
4. ✅ Un commit con mensaje inválido (ej: "cambios") es **rechazado** por `commit-msg` (debe ser ej: `feat: inicializar repo`).
5. ✅ El archivo `.env.example` existe y contiene las variables listadas arriba, sin valores reales sensibles.

## 📚 REFERENCIAS NORMATIVAS
- **ADR-013**: Stack Tecnológico.
- **ESPEC-008**: Estándares de Código.
- **NIST SP 800-53 CM-2**: Control de Configuración de Línea Base.

## 🔧 DEPENDENCIAS TÉCNICAS
```json
{
  "devDependencies": {
    "typescript": "5.3.3",
    "eslint": "8.56.0",
    "prettier": "3.2.4",
    "husky": "9.0.10",
    "lint-staged": "15.2.2",
    "@commitlint/cli": "18.6.0",
    "@commitlint/config-conventional": "18.6.0",
    "@types/node": "20.11.16"
  }
}
```
