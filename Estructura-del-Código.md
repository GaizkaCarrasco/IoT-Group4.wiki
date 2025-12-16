# Estructura del Código

## Arquitectura General

El proyecto está organizado en módulos independientes que se comunican a través de la base de datos SQLite y la API REST.

```
┌─────────────────────────────────────┐
│   PapeleraInteligente.py           │
│   (Sistema Principal)              │
│   - Hardware                        │
│   - Lógica de negocio               │
│   - Base de datos                   │
└──────────────┬──────────────────────┘
               │
               │ SQLite
               │
┌──────────────▼──────────────────────┐
│   papelera_inteligente.db          │
│   reciclaje.db                      │
└──────────────┬──────────────────────┘
               │
       ┌───────┴───────┐
       │               │
┌──────▼──────┐  ┌─────▼──────────┐
│papelera_api │  │papeleraWeb.html │
│.py          │  │                │
│(API REST)   │  │(Panel Web)     │
└─────────────┘  └────────────────┘
```

## Componentes Principales

### 1. PapeleraInteligente.py

Archivo principal que contiene todo el sistema embebido.

#### Clase `DatabaseManager`

**Responsabilidades:**
- Gestión de la base de datos SQLite
- Creación de tablas (usuarios, depósitos, estadísticas)
- Operaciones CRUD sobre usuarios y depósitos
- Actualización de estadísticas
- Gestión de puntos de reciclaje

**Métodos principales:**
- `inicializar_db()`: Crea las tablas si no existen
- `registrar_usuario(uid, nombre)`: Registra un nuevo usuario
- `guardar_deposito(uid, porcentaje, kg, nivel_final)`: Guarda un depósito
- `obtener_estadisticas()`: Obtiene estadísticas de todos los usuarios
- `actualizar_puntos_reciclaje()`: Descarga puntos desde API pública
- `obtener_punto_reciclaje_mas_cercano()`: Calcula el punto más cercano

#### Clase `WS1850S`

**Responsabilidades:**
- Comunicación I2C con el módulo RFID
- Inicialización del chip
- Lectura de UID de tarjetas RFID

**Métodos principales:**
- `init()`: Inicializa el módulo RFID
- `read_uid()`: Lee el UID de una tarjeta presente
- `close()`: Cierra la conexión I2C

#### Clase `SistemaPapelera`

**Responsabilidades:**
- Coordinación de todos los componentes
- Bucle principal del sistema
- Lógica de registro de depósitos
- Interfaz con el usuario (LCD)

**Flujo de ejecución:**
1. Inicialización de hardware (RFID, botón, sensor, LCD)
2. Inicialización de base de datos
3. Descarga de puntos de reciclaje
4. Bucle principal:
   - Lectura del estado del botón
   - Si presionado: lectura de sensor y RFID
   - Detección de tarjeta nueva
   - Conteo de 5 segundos
   - Registro del depósito
   - Actualización de LCD

**Métodos principales:**
- `calcular_porcentaje(distancia)`: Convierte distancia a porcentaje
- `mostrar_lcd(linea1, linea2)`: Actualiza la pantalla LCD
- `registrar_deposito(uid, porcentaje_depositado, porcentaje_final)`: Registra un depósito
- `ejecutar()`: Bucle principal del sistema

### 2. papelera_api.py

Servidor Flask que expone una API REST para acceso a los datos.

#### Endpoints Disponibles

**Usuarios y Depósitos:**
- `GET /api/usuarios`: Lista todos los usuarios
- `GET /api/depositos?limit=10&uid=XXX`: Lista depósitos (opcionalmente filtrados por usuario)

**Estadísticas:**
- `GET /api/estadisticas`: Estadísticas completas de todos los usuarios
- `GET /api/nivel-actual`: Nivel actual de la papelera

**Puntos de Reciclaje:**
- `GET /api/puntos-reciclaje?limit=10`: Lista de puntos ordenados por distancia
- `GET /api/punto-reciclaje-cercano`: Punto más cercano a la papelera

**Utilidades:**
- `GET /api/resumen`: Resumen completo del sistema
- `GET /api/health`: Estado de salud de la API

#### Funciones Auxiliares

- `get_db_connection(db_file)`: Obtiene conexión a SQLite
- `distancia_km(lat1, lon1, lat2, lon2)`: Calcula distancia usando fórmula de Haversine

### 3. papeleraWeb.html

Panel web interactivo construido con React y Tailwind CSS.

#### Componentes React

- `SmartBinDashboard`: Componente principal que contiene toda la lógica
- `Icons`: Conjunto de iconos emoji para la interfaz

#### Funcionalidades

- Visualización de usuarios registrados
- Lista de depósitos recientes
- Estadísticas en tiempo real
- Nivel actual de la papelera
- Lista de puntos de reciclaje cercanos
- Carga de datos desde API o archivos SQLite locales
- Actualización automática de datos

#### Tecnologías Utilizadas

- React 18 (via CDN)
- Tailwind CSS (via CDN)
- Babel Standalone (para JSX)
- SQL.js (para lectura de SQLite en el navegador)
- Fetch API (para comunicación con la API REST)

## Flujo de Datos

### Registro de un Depósito

```
Usuario presiona botón
    ↓
Usuario acerca tarjeta RFID
    ↓
Sistema detecta tarjeta (WS1850S.read_uid())
    ↓
Sistema mide nivel inicial (ultrasonic.get_distance())
    ↓
Usuario mantiene tarjeta 5 segundos
    ↓
Sistema mide nivel final
    ↓
Calcula porcentaje depositado
    ↓
DatabaseManager.guardar_deposito()
    ↓
Actualiza estadísticas
    ↓
Muestra confirmación en LCD
```

### Consulta desde el Panel Web

```
Usuario abre papeleraWeb.html
    ↓
Carga datos desde API (fetch /api/resumen)
    ↓
API consulta SQLite (papelera_inteligente.db)
    ↓
API devuelve JSON
    ↓
React renderiza datos en la interfaz
```

## Base de Datos

### Esquema de Datos

**Tabla `usuarios`:**
- `uid` (TEXT PRIMARY KEY): UID de la tarjeta RFID
- `nombre` (TEXT): Nombre del usuario
- `fecha_registro` (TIMESTAMP): Fecha de primer registro

**Tabla `depositos`:**
- `id` (INTEGER PRIMARY KEY): ID autoincremental
- `uid` (TEXT): Referencia a usuarios.uid
- `porcentaje_depositado` (INTEGER): Porcentaje depositado en este depósito
- `kg_estimado` (REAL): Kilogramos estimados
- `nivel_final` (INTEGER): Nivel final de la papelera (0-100%)
- `fecha` (TIMESTAMP): Fecha y hora del depósito

**Tabla `estadisticas`:**
- `uid` (TEXT PRIMARY KEY): Referencia a usuarios.uid
- `total_depositos` (INTEGER): Total de depósitos del usuario
- `kg_total` (REAL): Total de kilogramos depositados
- `ultima_actualizacion` (TIMESTAMP): Última actualización

**Tabla `puntos_reciclaje` (en reciclaje.db):**
- `id` (INTEGER PRIMARY KEY): ID autoincremental
- `nombre` (TEXT): Nombre del punto
- `direccion` (TEXT): Dirección completa
- `municipio` (TEXT): Municipio
- `lat` (REAL): Latitud
- `lon` (REAL): Longitud

## Manejo de Errores

- **Lectura RFID fallida**: El sistema continúa intentando sin interrumpir
- **Sensor ultrasónico fuera de rango**: Se limita el porcentaje entre 0-100%
- **Error de base de datos**: Se muestran mensajes de error en consola
- **API no disponible**: El panel web muestra mensaje de error y permite cargar datos locales
- **Sin conexión a internet**: El sistema funciona normalmente excepto para actualizar puntos de reciclaje

