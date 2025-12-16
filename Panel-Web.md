# Panel Web

El panel web proporciona una interfaz visual e interactiva para monitorear y visualizar los datos del sistema de papelera inteligente.

## Características

- Visualización de estadísticas en tiempo real
- Lista de usuarios registrados
- Historial de depósitos
- Nivel actual de la papelera
- Puntos de reciclaje cercanos
- Carga de datos desde API o archivos SQLite locales
- Actualización manual de datos

## Tecnologías Utilizadas

- **React 18**: Framework de interfaz de usuario
- **Tailwind CSS**: Estilos y diseño responsive
- **SQL.js**: Lectura de archivos SQLite en el navegador
- **Fetch API**: Comunicación con la API REST

## Uso del Panel

### Carga de Datos desde la API

1. Asegúrate de que la API REST esté ejecutándose (`python papelera_api.py`)
2. Verifica que la URL de la API sea correcta (por defecto: `http://localhost:5000`)
3. Haz clic en el botón "Cargar Datos" o "▶Cargar desde API"
4. Los datos se cargarán automáticamente y se mostrarán en la interfaz

### Carga de Datos desde Archivo SQLite

1. Haz clic en "Cargar desde Archivo"
2. Selecciona el archivo `papelera_inteligente.db` desde tu sistema
3. Los datos se cargarán y mostrarán en la interfaz
4. También puedes cargar `reciclaje.db` para ver puntos de reciclaje

### Secciones del Panel

#### 1. Resumen General

Muestra un resumen rápido del estado del sistema:
- Número total de usuarios
- Número total de depósitos
- Kilogramos totales reciclados
- Nivel actual de la papelera

#### 2. Usuarios

Lista todos los usuarios registrados con:
- UID de la tarjeta RFID
- Nombre del usuario
- Fecha de registro

#### 3. Depósitos Recientes

Muestra los últimos depósitos registrados con:
- Fecha y hora
- Usuario que realizó el depósito
- Porcentaje depositado
- Kilogramos estimados
- Nivel final de la papelera

#### 4. Estadísticas

Tabla de estadísticas por usuario:
- Nombre del usuario
- Total de depósitos realizados
- Kilogramos totales depositados
- Última actualización

Ordenada por kilogramos totales (mayor a menor).

#### 5. Puntos de Reciclaje

Lista de puntos de reciclaje cercanos ordenados por distancia:
- Nombre del punto
- Dirección completa
- Municipio
- Distancia desde la papelera (en kilómetros)

## Configuración

### Cambiar URL de la API

Si la API está ejecutándose en otra dirección o puerto:

1. Modifica la URL en el campo de texto superior
2. Haz clic en "Actualizar" o simplemente carga los datos nuevamente

Ejemplos de URLs:
- `http://localhost:5000` (local)
- `http://192.168.1.100:5000` (red local)

## Solución de Problemas

### El panel no carga datos desde la API

1. Verifica que la API esté ejecutándose
2. Comprueba la URL de la API (debe ser accesible desde tu navegador)
3. Abre la consola del navegador (F12) para ver errores
4. Verifica que CORS esté habilitado en la API (ya está configurado)

### Error al cargar archivo SQLite

1. Asegúrate de seleccionar un archivo `.db` válido
2. Verifica que el archivo no esté corrupto
3. El archivo debe ser una base de datos SQLite válida creada por el sistema

### Los datos no se actualizan

- Los datos se cargan bajo demanda (no hay actualización automática)
- Haz clic en "Cargar Datos" para refrescar
- Si cargaste desde archivo, vuelve a cargar el archivo para ver cambios

### Problemas de CORS

Si accedes al panel desde otro dominio:
- La API ya tiene CORS habilitado para todas las solicitudes
- Si tienes problemas, verifica la configuración de `flask-cors` en `papelera_api.py`

## Mejoras Futuras

Posibles mejoras que puedes implementar:

- **Actualización automática**: Polling cada X segundos
- **Gráficos**: Visualización de tendencias con Chart.js
- **Filtros**: Filtrar depósitos por fecha o usuario
- **Exportación**: Descargar datos como CSV o JSON
- **Modo oscuro**: Tema oscuro para el panel
- **Notificaciones**: Alertas cuando la papelera está llena

## Compatibilidad

El panel web es compatible con:
- Chrome/Edge (recomendado)
- Firefox
- Safari
- Navegadores móviles (diseño responsive)

Requiere JavaScript habilitado y soporte para:
- ES6+ (arrow functions, destructuring, etc.)
- Fetch API
- File API (para carga de archivos)

