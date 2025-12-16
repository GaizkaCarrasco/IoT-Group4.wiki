# API REST

La API REST proporciona acceso programático a todos los datos del sistema de papelera inteligente.

## Base URL

Por defecto: `http://localhost:5000`

## Endpoints Disponibles

### Usuarios

#### GET /api/usuarios

Obtiene la lista de todos los usuarios registrados.

**Respuesta:**
```json
{
  "usuarios": [
    {
      "uid": "A1B2C3D4",
      "nombre": "User-C3D4",
      "fecha_registro": "2025-01-01 10:00:00"
    }
  ],
  "total": 1
}
```

### Depósitos

#### GET /api/depositos

Obtiene la lista de depósitos registrados.

**Parámetros de consulta:**
- `limit` (opcional): Número máximo de resultados (default: 10)
- `uid` (opcional): Filtrar por UID de usuario

**Ejemplos:**
```
GET /api/depositos
GET /api/depositos?limit=20
GET /api/depositos?uid=A1B2C3D4
GET /api/depositos?limit=5&uid=A1B2C3D4
```

**Respuesta:**
```json
{
  "depositos": [
    {
      "id": 1,
      "uid": "A1B2C3D4",
      "nombre": "User-C3D4",
      "porcentaje": 15,
      "kg": 0.75,
      "nivel": 35,
      "fecha": "2025-01-01 10:05:00"
    }
  ],
  "total": 1
}
```

### Estadísticas

#### GET /api/estadisticas

Obtiene estadísticas completas de todos los usuarios.

**Respuesta:**
```json
{
  "estadisticas": [
    {
      "uid": "A1B2C3D4",
      "nombre": "User-C3D4",
      "total_depositos": 5,
      "kg_total": 3.25,
      "ultima_actualizacion": "2025-01-01 10:05:00"
    }
  ],
  "totales": {
    "kg_total": 3.25,
    "total_depositos": 5,
    "nivel_actual": 35
  }
}
```

#### GET /api/nivel-actual

Obtiene el nivel actual de llenado de la papelera.

**Respuesta:**
```json
{
  "nivel": 35
}
```

### Puntos de Reciclaje

#### GET /api/puntos-reciclaje

Obtiene la lista de puntos de reciclaje ordenados por distancia (más cercano primero).

**Parámetros de consulta:**
- `limit` (opcional): Número máximo de resultados (default: 10)

**Ejemplo:**
```
GET /api/puntos-reciclaje?limit=5
```

**Respuesta:**
```json
{
  "puntos": [
    {
      "nombre": "Punto Limpio Centro",
      "direccion": "Calle Ejemplo, 123",
      "municipio": "Madrid",
      "lat": 40.4168,
      "lon": -3.7038,
      "distancia_km": 0.5
    }
  ],
  "total": 15
}
```

#### GET /api/punto-reciclaje-cercano

Obtiene el punto de reciclaje más cercano a la papelera.

**Respuesta:**
```json
{
  "nombre": "Punto Limpio Centro",
  "direccion": "Calle Ejemplo, 123",
  "municipio": "Madrid",
  "lat": 40.4168,
  "lon": -3.7038,
  "distancia_km": 0.5
}
```

### Utilidades

#### GET /api/resumen

Obtiene un resumen completo del estado del sistema.

**Respuesta:**
```json
{
  "usuarios": 3,
  "depositos": 15,
  "kg_total": 12.5,
  "nivel_actual": 65,
  "punto_reciclaje_cercano": {
    "nombre": "Punto Limpio Centro",
    "direccion": "Calle Ejemplo, 123",
    "municipio": "Madrid",
    "distancia_km": 0.5
  }
}
```

#### GET /api/health

Verifica el estado de salud de la API y las bases de datos.

**Respuesta:**
```json
{
  "status": "ok",
  "db_papelera": true,
  "db_reciclaje": true
}
```

## Códigos de Estado HTTP

- `200 OK`: Solicitud exitosa
- `404 Not Found`: Recurso no encontrado
- `500 Internal Server Error`: Error del servidor

## Ejemplos de Uso

### Python

```python
import requests

base_url = "http://localhost:5000"

# Obtener usuarios
response = requests.get(f"{base_url}/api/usuarios")
usuarios = response.json()

# Obtener depósitos recientes
response = requests.get(f"{base_url}/api/depositos?limit=10")
depositos = response.json()

# Obtener estadísticas
response = requests.get(f"{base_url}/api/estadisticas")
stats = response.json()
```

### JavaScript (Fetch API)

```javascript
const baseUrl = 'http://localhost:5000';

// Obtener usuarios
fetch(`${baseUrl}/api/usuarios`)
  .then(response => response.json())
  .then(data => console.log(data));

// Obtener nivel actual
fetch(`${baseUrl}/api/nivel-actual`)
  .then(response => response.json())
  .then(data => console.log(`Nivel: ${data.nivel}%`));
```

### cURL

```bash
# Obtener usuarios
curl http://localhost:5000/api/usuarios

# Obtener depósitos
curl http://localhost:5000/api/depositos?limit=5

# Obtener estadísticas
curl http://localhost:5000/api/estadisticas

# Verificar salud
curl http://localhost:5000/api/health
```

## CORS

La API tiene CORS habilitado para permitir solicitudes desde el panel web. Todas las solicitudes desde `papeleraWeb.html` son permitidas.

## Limitaciones

- La API es de solo lectura (no hay endpoints POST/PUT/DELETE)
- Los datos se escriben únicamente desde `PapeleraInteligente.py`
- El límite por defecto de depósitos es 10 (configurable con parámetro `limit`)

## Rendimiento

- La API está diseñada para uso local
- Las consultas a SQLite son rápidas (< 100ms típicamente)
- No se recomienda exponer la API públicamente sin autenticación

