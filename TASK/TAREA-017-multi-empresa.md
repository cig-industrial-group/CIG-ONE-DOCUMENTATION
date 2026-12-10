# 📝 TAREA-017: ADR-019 Multi-Empresa (Aislamiento de Datos)

## 🎯 CONTEXTO DEL PROYECTO
- **Nombre**: CIG ONE
- **Visión**: Soportar múltiples empresas con aislamiento de datos.

## 🛡️ PRINCIPIOS FUNDAMENTALES
1. **Aislamiento Estricto**: Los datos de una empresa nunca deben ser accesibles por otra.
2. **Transparencia**: El aislamiento debe ser transparente para el usuario final.

## 🚫 PROHIBICIONES ABSOLUTAS
- 🚫 Permitir queries que crucen boundaries de empresa sin validación explícita.
- 🚫 Hardcodear `empresaId` en el código.

## 🎯 MISIÓN
Decidir e implementar la estrategia de multi-empresa. La opción recomendada es **instancia-por-empresa** (cada empresa tiene su propia BD), ya que el modelo de negocio es on-premise y cada cliente opera de forma autónoma.

## 📁 ARCHIVOS ESPERADOS
```text
/docs/adr
└── 019-multi-empresa.md

/src/core/empresa
└── services/
    └── empresa-context.service.ts
```

## 📋 IMPLEMENTACIÓN DETALLADA

**`docs/adr/019-multi-empresa.md`** (Extracto):
```markdown
# ADR-019: Estrategia Multi-Empresa

## Decisión
Adoptar **instancia-por-empresa** (database-per-tenant).

## Justificación
- El modelo de negocio es on-premise: cada cliente instala en su propia infraestructura.
- El aislamiento físico (BD separada) es más seguro que el aislamiento lógico (RLS).
- Simplifica backups, migraciones y cumplimiento normativo por cliente.
- No hay necesidad de queries cross-tenant.

## Consecuencias
- Cada empresa tiene su propia instancia de PostgreSQL.
- El Core se despliega una vez por empresa.
- No hay "super-admin" que pueda ver datos de múltiples empresas.
```

**`empresa/services/empresa-context.service.ts`**:
```typescript
/**
 * Servicio que proporciona el contexto de la empresa actual.
 * En el modelo instancia-por-empresa, esto es simplemente el identificador
 * de la instancia actual (obtenido de variables de entorno).
 */
export class EmpresaContextService {
  private empresaId: string;

  constructor() {
    this.empresaId = process.env.EMPRESA_ID || 'default';
  }

  getEmpresaId(): string {
    return this.empresaId;
  }

  /**
   * En el modelo instancia-por-empresa, no hay necesidad de filtrar por empresaId
   * porque toda la BD pertenece a una sola empresa.
   */
  getDatabaseUrl(): string {
    return process.env.DATABASE_URL || '';
  }
}

export const empresaContextService = new EmpresaContextService();
```

## ✅ CRITERIOS DE ACEPTACIÓN VERIFICABLES
1. ✅ El ADR-019 documenta la decisión de usar instancia-por-empresa.
2. ✅ `EmpresaContextService` proporciona el `empresaId` desde variables de entorno.
3. ✅ No hay queries que crucen boundaries de empresa (porque cada instancia tiene su propia BD).

## 📚 REFERENCIAS NORMATIVAS
- **ISO/IEC 27001 A.8.15**: Segregación de datos.
- **NIST SP 800-53 SC-28**: Protection of Information at Rest.
