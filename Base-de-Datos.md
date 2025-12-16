# Base de Datos

El sistema utiliza dos bases de datos SQLite para almacenar información.

## Base de Datos Principal: papelera_inteligente.db

Almacena toda la información relacionada con usuarios, depósitos y estadísticas.

### Tabla: usuarios

Almacena información de los usuarios registrados.

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `uid` | TEXT PRIMARY KEY | UID único de la tarjeta RFID (4 bytes en hexadecimal) |
| `nombre` | TEXT NOT NULL | Nombre del usuario (generado automáticamente como "User-XXXX") |
| `fecha_registro` | TIMESTAMP | Fecha y hora del primer registro (auto-generado) |

**Ejemplo de datos:**
```
uid: "A1B2C3D4"
nombre: "User-C3D4"
fecha_registro: "2025-01-01 10:00:00"
```

### Tabla: depositos

Registra cada depósito realizado por los usuarios.

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | INTEGER PRIMARY KEY AUTOINCREMENT | ID único del depósito |
| `uid` | TEXT NOT NULL | UID del usuario que realizó el depósito (FK a usuarios.uid) |
| `porcentaje_depositado` | INTEGER NOT NULL | Porcentaje de capacidad depositado (0-100) |
| `kg_estimado` | REAL NOT NULL | Kilogramos estimados del depósito |
| `nivel_final` | INTEGER NOT NULL | Nivel final de la papelera después del depósito (0-100%) |
| `fecha` | TIMESTAMP | Fecha y hora del depósito (auto-generado) |

**Ejemplo de datos:**
```
id: 1
uid: "A1B2C3D4"
porcentaje_depositado: 15
kg_estimado: 0.75
nivel_final: 35
fecha: "2025-01-01 10:05:00"
```

**Cálculo de kg_estimado:**
```python
kg = porcentaje_depositado * 0.05  # Aproximación: 1% = 0.05 kg
```

### Tabla: estadisticas

Mantiene estadísticas agregadas por usuario.

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `uid` | TEXT PRIMARY KEY | UID del usuario (FK a usuarios.uid) |
| `total_depositos` | INTEGER DEFAULT 0 | Número total de depósitos realizados |
| `kg_total` | REAL DEFAULT 0.0 | Total de kilogramos depositados |
| `ultima_actualizacion` | TIMESTAMP | Última vez que se actualizaron las estadísticas |

**Ejemplo de datos:**
```
uid: "A1B2C3D4"
total_depositos: 5
kg_total: 3.25
ultima_actualizacion: "2025-01-01 10:05:00"
```

**Actualización automática:**
Las estadísticas se actualizan automáticamente cada vez que se registra un depósito mediante un trigger o actualización explícita en el código.

## Base de Datos Secundaria: reciclaje.db

Almacena información de puntos de reciclaje descargados desde la API pública de Madrid.

### Tabla: puntos_reciclaje

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | INTEGER PRIMARY KEY AUTOINCREMENT | ID único del punto |
| `nombre` | TEXT | Nombre del punto de reciclaje |
| `direccion` | TEXT | Dirección completa |
| `municipio` | TEXT | Municipio donde se encuentra |
| `lat` | REAL | Latitud (coordenada GPS) |
| `lon` | REAL | Longitud (coordenada GPS) |

**Ejemplo de datos:**
```
id: 1
nombre: "Punto Limpio Centro"
direccion: "Calle Ejemplo, 123"
municipio: "Madrid"
lat: 40.4168
lon: -3.7038
```

**Fuente de datos:**
Los datos se descargan desde la API pública del Ayuntamiento de Madrid:
```
https://datos.madrid.es/egob/catalogo/212625-0-puntos-limpios.json
```

## Relaciones entre Tablas

```
usuarios (1) ────< (N) depositos
usuarios (1) ────< (1) estadisticas
```

- Un usuario puede tener múltiples depósitos
- Cada usuario tiene exactamente un registro de estadísticas
- Los depósitos están vinculados a un usuario mediante `uid`

## Consultas Útiles

### Obtener todos los usuarios con sus estadísticas

```sql
SELECT u.uid, u.nombre, e.total_depositos, e.kg_total
FROM usuarios u
JOIN estadisticas e ON u.uid = e.uid
ORDER BY e.kg_total DESC;
```

### Obtener depósitos de un usuario específico

```sql
SELECT d.fecha, d.porcentaje_depositado, d.kg_estimado, d.nivel_final
FROM depositos d
WHERE d.uid = 'A1B2C3D4'
ORDER BY d.fecha DESC;
```

### Obtener el último depósito

```sql
SELECT * FROM depositos
ORDER BY fecha DESC
LIMIT 1;
```

### Calcular totales generales

```sql
SELECT 
    COUNT(DISTINCT uid) as total_usuarios,
    COUNT(*) as total_depositos,
    SUM(kg_estimado) as kg_total
FROM depositos;
```

### Encontrar punto de reciclaje más cercano

```sql
-- Requiere cálculo de distancia (implementado en Python)
SELECT nombre, direccion, lat, lon
FROM puntos_reciclaje
WHERE lat IS NOT NULL AND lon IS NOT NULL;
```

## Mantenimiento

### Respaldar Bases de Datos

```bash
# Crear respaldo
cp papelera_inteligente.db papelera_inteligente_backup_$(date +%Y%m%d).db
cp reciclaje.db reciclaje_backup_$(date +%Y%m%d).db
```

### Verificar Integridad

```sql
-- Verificar usuarios sin estadísticas
SELECT u.uid, u.nombre
FROM usuarios u
LEFT JOIN estadisticas e ON u.uid = e.uid
WHERE e.uid IS NULL;

-- Verificar depósitos sin usuario
SELECT d.id, d.uid
FROM depositos d
LEFT JOIN usuarios u ON d.uid = u.uid
WHERE u.uid IS NULL;
```

### Limpiar Datos (Cuidado)

```sql
-- Eliminar todos los depósitos (las estadísticas se deben actualizar manualmente)
DELETE FROM depositos;

-- Eliminar todos los usuarios (requiere eliminar depósitos primero)
DELETE FROM depositos;
DELETE FROM estadisticas;
DELETE FROM usuarios;
```

## Tamaño Estimado

- **papelera_inteligente.db**: ~1 KB por usuario + ~100 bytes por depósito
- **reciclaje.db**: ~200 bytes por punto de reciclaje (típicamente ~50 puntos = ~10 KB)

Para un uso normal (10 usuarios, 100 depósitos), el tamaño total sería aproximadamente 15-20 KB.

## Migración y Portabilidad

Las bases de datos SQLite son archivos portables. Puedes:

1. Copiar los archivos `.db` a otro sistema
2. Abrirlos con cualquier cliente SQLite
3. Usarlos en el panel web mediante SQL.js
4. Respaldarlos fácilmente (solo copiar el archivo)

## Acceso desde el Panel Web

El panel web (`papeleraWeb.html`) puede cargar archivos SQLite directamente usando SQL.js, permitiendo visualizar datos sin necesidad de la API REST.

