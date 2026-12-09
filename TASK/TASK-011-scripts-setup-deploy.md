# 📝 TAREA-011: Scripts de Setup y Deploy

## 🎯 CONTEXTO DEL PROYECTO

**Nombre**: CIG ONE  
**Visión**: Ecosistema empresarial modular para manufactura industrial con arquitectura Core + Módulos Descargables  
**Modelo**: Licenciamiento por módulos (perpetuo/suscripción) con validación online + grace period 72h  
**Arquitectura**: Core (cascarón base) + Módulos independientes descargables desde GitHub Releases  
**Stack Tecnológico**:
- Framework: Next.js 16 (App Router)
- UI: React 19
- Lenguaje: TypeScript (modo estricto)
- ORM: Prisma (latest)
- Base de Datos: PostgreSQL 16+
- Runtime: Bun (latest)

## 🛡️ PRINCIPIOS FUNDAMENTALES

1. **Reproducibilidad**: Los scripts deben ser ejecutables en cualquier entorno sin intervención manual
2. **Fail-Fast**: Si una verificación falla, el script se detiene inmediatamente
3. **Seguridad**: Los scripts no deben exponer credenciales en logs o salida estándar
4. **Documentación**: Cada script debe tener comentarios claros y documentación en README
5. **Validación**: Verificar prerequisitos antes de ejecutar operaciones críticas

## 🚫 PROHIBICIONES ABSOLUTAS

- Hardcodear credenciales en scripts
- Omitir validación de variables de entorno críticas
- Ejecutar migraciones sin backup previo (en producción)
- Permitir que el script continúe si falla una verificación crítica
- Exponer contraseñas o tokens en logs
- Usar comandos destructivos sin confirmación (en producción)
- Asumir que el entorno ya está configurado

## 🎯 MISIÓN

Crear scripts reproducibles y seguros para levantar el entorno de desarrollo, ejecutar migraciones de base de datos, realizar el seed inicial y preparar el despliegue en producción. Incluir validación de entorno, manejo de errores y documentación clara.

## 📁 ARCHIVOS ESPERADOS

```
/scripts
├── setup-dev.sh
├── setup-prod.sh
├── verify-env.sh
├── backup-db.sh
├── restore-db.sh
├── migrate.sh
├── seed.sh
└── deploy.sh

/docker
├── Dockerfile
├── docker-compose.yml
└── docker-compose.prod.yml

/README.md (actualizar con instrucciones de scripts)
```

## 📋 IMPLEMENTACIÓN DETALLADA

### verify-env.sh (Verificación de entorno)

```bash
#!/bin/bash

# Script de verificación de entorno
# Uso: ./scripts/verify-env.sh [dev|prod]

set -e  # Exit on error

ENVIRONMENT=${1:-dev}

echo "🔍 Verificando entorno para: $ENVIRONMENT"
echo "========================================="

# Verificar que .env existe
if [ ! -f .env ]; then
  echo "❌ ERROR: Archivo .env no encontrado"
  echo "   Copia .env.example a .env y configura las variables"
  exit 1
fi

echo "✅ Archivo .env encontrado"

# Cargar variables de entorno
source .env

# Verificar variables críticas
REQUIRED_VARS=(
  "DATABASE_URL"
  "JWT_SECRET"
  "ARGON2_TIME_COST"
  "ARGON2_MEMORY_COST"
  "ARGON2_PARALLELISM"
)

if [ "$ENVIRONMENT" = "prod" ]; then
  REQUIRED_VARS+=(
    "BOOTSTRAP_REMOTE_URL"
    "LICENSE_VALIDATION_URL"
    "LICENSE_KEY"
    "INSTANCE_ID"
  )
fi

MISSING_VARS=()

for var in "${REQUIRED_VARS[@]}"; do
  if [ -z "${!var}" ]; then
    MISSING_VARS+=("$var")
  fi
done

if [ ${#MISSING_VARS[@]} -gt 0 ]; then
  echo "❌ ERROR: Faltan variables de entorno obligatorias:"
  for var in "${MISSING_VARS[@]}"; do
    echo "   - $var"
  done
  exit 1
fi

echo "✅ Todas las variables de entorno obligatorias están configuradas"

# Verificar que DATABASE_URL es accesible
echo "🔍 Verificando conexión a base de datos..."
if ! bunx prisma db pull --print > /dev/null 2>&1; then
  echo "❌ ERROR: No se puede conectar a la base de datos"
  echo "   Verifica que DATABASE_URL es correcta y la BD está corriendo"
  exit 1
fi

echo "✅ Conexión a base de datos exitosa"

# Verificar que Bun está instalado
if ! command -v bun &> /dev/null; then
  echo "❌ ERROR: Bun no está instalado"
  echo "   Instala Bun desde: https://bun.sh"
  exit 1
fi

echo "✅ Bun está instalado (versión: $(bun --version))"

# Verificar que PostgreSQL está corriendo (solo en dev)
if [ "$ENVIRONMENT" = "dev" ]; then
  if ! pg_isready -h localhost -p 5432 > /dev/null 2>&1; then
    echo "⚠️  ADVERTENCIA: PostgreSQL no parece estar corriendo en localhost:5432"
    echo "   Si usas Docker, ejecuta: docker-compose up -d postgres"
  else
    echo "✅ PostgreSQL está corriendo"
  fi
fi

echo "========================================="
echo "✅ Verificación de entorno completada"
```

### setup-dev.sh (Setup de desarrollo)

```bash
#!/bin/bash

# Script de setup para entorno de desarrollo
# Uso: ./scripts/setup-dev.sh

set -e

echo "🚀 Iniciando setup de desarrollo"
echo "========================================="

# 1. Verificar entorno
./scripts/verify-env.sh dev

# 2. Instalar dependencias
echo "📦 Instalando dependencias..."
bun install

# 3. Generar cliente de Prisma
echo "🔧 Generando cliente de Prisma..."
bunx prisma generate

# 4. Ejecutar migraciones
echo "🗄️  Ejecutando migraciones de base de datos..."
bunx prisma migrate dev --name init

# 5. Ejecutar seed
echo "🌱 Ejecutando seed de base de datos..."
bunx prisma db seed

# 6. Crear directorio de módulos activos
echo "📁 Creando directorio de módulos activos..."
mkdir -p modulos-activos

# 7. Iniciar servidor de desarrollo
echo "🎉 Setup completado!"
echo ""
echo "📝 Credenciales del administrador inicial:"
echo "   Email: admin@cig-one.local"
echo "   Contraseña: (revisar salida del seed)"
echo ""
echo "⚠️  IMPORTANTE: Cambia la contraseña en el primer login"
echo ""
echo "🚀 Iniciando servidor de desarrollo..."
bun dev
```

### setup-prod.sh (Setup de producción)

```bash
#!/bin/bash

# Script de setup para entorno de producción
# Uso: ./scripts/setup-prod.sh

set -e

echo "🚀 Iniciando setup de producción"
echo "========================================="

# 1. Verificar entorno
./scripts/verify-env.sh prod

# 2. Instalar dependencias de producción
echo "📦 Instalando dependencias de producción..."
bun install --production

# 3. Generar cliente de Prisma
echo "🔧 Generando cliente de Prisma..."
bunx prisma generate

# 4. Backup de base de datos (si existe)
if bunx prisma db pull --print > /dev/null 2>&1; then
  echo "💾 Realizando backup de base de datos..."
  ./scripts/backup-db.sh
fi

# 5. Ejecutar migraciones
echo "🗄️  Ejecutando migraciones de base de datos..."
bunx prisma migrate deploy

# 6. Ejecutar seed (solo si es la primera vez)
echo "🌱 Verificando si es necesario ejecutar seed..."
ADMIN_EXISTS=$(bunx prisma db execute --stdin <<< "SELECT COUNT(*) FROM \"User\" WHERE email = 'admin@cig-one.local';" | grep -c "1" || true)

if [ "$ADMIN_EXISTS" -eq 0 ]; then
  echo "🌱 Ejecutando seed de base de datos..."
  bunx prisma db seed
else
  echo "✅ Usuario admin ya existe, omitiendo seed"
fi

# 7. Crear directorio de módulos activos
echo "📁 Creando directorio de módulos activos..."
mkdir -p modulos-activos

# 8. Construir aplicación
echo "🔨 Construyendo aplicación..."
bun run build

echo "========================================="
echo "✅ Setup de producción completado!"
echo ""
echo "🚀 Para iniciar el servidor:"
echo "   bun start"
```

### backup-db.sh (Backup de base de datos)

```bash
#!/bin/bash

# Script de backup de base de datos
# Uso: ./scripts/backup-db.sh [nombre_backup]

set -e

BACKUP_NAME=${1:-"backup-$(date +%Y%m%d-%H%M%S)"}
BACKUP_DIR="./backups"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)

echo "💾 Iniciando backup de base de datos"
echo "   Nombre: $BACKUP_NAME"
echo "========================================="

# Crear directorio de backups si no existe
mkdir -p "$BACKUP_DIR"

# Cargar variables de entorno
source .env

# Extraer credenciales de DATABASE_URL
DB_HOST=$(echo $DATABASE_URL | sed -n 's/.*@\([^:]*\):.*/\1/p')
DB_PORT=$(echo $DATABASE_URL | sed -n 's/.*:\([0-9]*\)\/.*/\1/p')
DB_NAME=$(echo $DATABASE_URL | sed -n 's/.*\/\([^?]*\).*/\1/p')
DB_USER=$(echo $DATABASE_URL | sed -n 's/\/\/\([^:]*\):.*/\1/p')
DB_PASSWORD=$(echo $DATABASE_URL | sed -n 's/\/\/[^:]*:\([^@]*\)@.*/\1/p')

export PGPASSWORD="$DB_PASSWORD"

# Realizar backup
BACKUP_FILE="$BACKUP_DIR/${BACKUP_NAME}-${TIMESTAMP}.sql"

echo "📝 Creando backup en: $BACKUP_FILE"
pg_dump -h "$DB_HOST" -p "$DB_PORT" -U "$DB_USER" -d "$DB_NAME" -F c -f "$BACKUP_FILE"

if [ $? -eq 0 ]; then
  echo "✅ Backup creado exitosamente"
  echo "   Tamaño: $(du -h "$BACKUP_FILE" | cut -f1)"
else
  echo "❌ ERROR: Falló la creación del backup"
  exit 1
fi

# Limpiar variable de entorno
unset PGPASSWORD

echo "========================================="
echo "✅ Backup completado"
```

### restore-db.sh (Restauración de base de datos)

```bash
#!/bin/bash

# Script de restauración de base de datos
# Uso: ./scripts/restore-db.sh <archivo_backup>

set -e

if [ -z "$1" ]; then
  echo "❌ ERROR: Debes especificar el archivo de backup"
  echo "   Uso: ./scripts/restore-db.sh <archivo_backup>"
  exit 1
fi

BACKUP_FILE=$1

if [ ! -f "$BACKUP_FILE" ]; then
  echo "❌ ERROR: Archivo de backup no encontrado: $BACKUP_FILE"
  exit 1
fi

echo "⚠️  ADVERTENCIA: Esto restaurará la base de datos desde: $BACKUP_FILE"
echo "   Todos los datos actuales serán PERDIDOS"
read -p "¿Estás seguro? (escribe 'SI' para confirmar): " CONFIRM

if [ "$CONFIRM" != "SI" ]; then
  echo "❌ Operación cancelada"
  exit 0
fi

echo "🔄 Iniciando restauración de base de datos"
echo "========================================="

# Cargar variables de entorno
source .env

# Extraer credenciales de DATABASE_URL
DB_HOST=$(echo $DATABASE_URL | sed -n 's/.*@\([^:]*\):.*/\1/p')
DB_PORT=$(echo $DATABASE_URL | sed -n 's/.*:\([0-9]*\)\/.*/\1/p')
DB_NAME=$(echo $DATABASE_URL | sed -n 's/.*\/\([^?]*\).*/\1/p')
DB_USER=$(echo $DATABASE_URL | sed -n 's/\/\/\([^:]*\):.*/\1/p')
DB_PASSWORD=$(echo $DATABASE_URL | sed -n 's/\/\/[^:]*:\([^@]*\)@.*/\1/p')

export PGPASSWORD="$DB_PASSWORD"

# Realizar restauración
echo "📝 Restaurando desde: $BACKUP_FILE"
pg_restore -h "$DB_HOST" -p "$DB_PORT" -U "$DB_USER" -d "$DB_NAME" -c -
```

> ⚠️ **Nota de integridad**: el contenido recibido de esta tarea terminó abruptamente en `restore-db.sh` (línea `pg_restore ... -c -`). Faltan el resto de ese script, `migrate.sh`, `seed.sh`, `deploy.sh`, los archivos Docker, los criterios de aceptación, las referencias normativas y las dependencias técnicas.
