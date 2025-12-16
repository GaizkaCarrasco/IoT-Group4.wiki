# Instalación y Configuración

## Requisitos Previos

### Hardware
- Raspberry Pi (modelo 3B+ o superior recomendado)
- Grove Base Hat para Raspberry Pi
- Módulo RFID/NFC WS1850S
- Sensor Ultrasónico Grove Ultrasonic Ranger
- Botón Grove (o botón estándar)
- Display LCD Grove JHD1802 (16x2 con adaptador I2C)
- Tarjetas RFID/NFC para pruebas

### Software
- Raspberry Pi OS (Raspbian) o sistema Linux compatible
- Python 3.7 o superior
- pip (gestor de paquetes de Python)
- Navegador web moderno (Chrome, Firefox, Edge)

## Instalación Paso a Paso

### 1. Configuración del Sistema Operativo

```bash
# Actualizar el sistema
sudo apt update
sudo apt upgrade -y

# Instalar herramientas de desarrollo
sudo apt install python3-pip python3-dev -y
```

### 2. Instalación de Librerías del Sistema

```bash
# Instalar librerías para I2C y GPIO
sudo apt install python3-smbus i2c-tools -y

# Habilitar I2C (si no está habilitado)
sudo raspi-config
# Navigate to: Interfacing Options → I2C → Enable
```

### 3. Instalación de Librerías Grove

```bash
# Instalar librerías Grove para Python
pip3 install grove.py

# O si tienes problemas, instalar desde GitHub:
git clone https://github.com/Seeed-Studio/grove.py
cd grove.py
sudo python3 setup.py install
```

### 4. Instalación de Dependencias del Proyecto

```bash
# Navegar al directorio del proyecto
cd /ruta/a/IoT-Group4

# Instalar dependencias desde requirements.txt
pip3 install -r requirements.txt
```

Las dependencias incluyen:
- `flask==3.0.0`: Servidor web para la API REST
- `flask-cors==4.0.0`: Soporte CORS para el panel web
- `requests==2.31.0`: Cliente HTTP para API de puntos de reciclaje
- `smbus2==0.4.3`: Comunicación I2C

### 5. Conexión del Hardware

Verifica las conexiones según el diagrama en [Hardware y Sensores](Hardware-y-Sensores):

1. **Grove Base Hat**: Conecta al GPIO de la Raspberry Pi
2. **RFID WS1850S**: Conecta a cualquier puerto I2C del Grove Base Hat
3. **Sensor Ultrasónico**: Conecta al puerto D18 (GPIO 18)
4. **Botón**: Conecta al puerto D5 (GPIO 5)
5. **LCD JHD1802**: Conecta a cualquier puerto I2C del Grove Base Hat

### 6. Verificación del Hardware

```bash
# Verificar dispositivos I2C conectados
sudo i2cdetect -y 1

# Deberías ver el RFID en la dirección 0x28
# El LCD puede aparecer en otra dirección (depende del adaptador)
```

### 7. Configuración de Coordenadas

Edita los archivos `PapeleraInteligente.py` y `papelera_api.py` para configurar las coordenadas de tu papelera:

```python
# Coordenadas de la papelera (ejemplo: centro de Madrid)
LAT_PAPELERA = 40.4168  # Latitud
LON_PAPELERA = -3.7038  # Longitud
```

Puedes obtener las coordenadas de tu ubicación desde:
- Google Maps (clic derecho → coordenadas)
- OpenStreetMap
- Cualquier servicio de geolocalización

### 8. Prueba del Sistema

#### Ejecutar el Sistema Principal

```bash
python3 PapeleraInteligente.py
```

Deberías ver:
- Mensaje de inicialización de base de datos
- Descarga de puntos de reciclaje
- Información del punto más cercano
- Mensaje "Sistema listo" en el LCD

#### Ejecutar la API REST (en otra terminal)

```bash
python3 papelera_api.py
```

Deberías ver:
- Lista de endpoints disponibles
- Mensaje "Iniciando servidor en http://localhost:5000"

#### Probar la API

```bash
# En otra terminal, probar el endpoint de salud
curl http://localhost:5000/api/health

# Debería devolver:
# {"status":"ok","db_papelera":true,"db_reciclaje":true}
```

#### Abrir el Panel Web

1. Abre `papeleraWeb.html` en tu navegador
2. Verifica que la URL de la API sea `http://localhost:5000`
3. Haz clic en "Cargar Datos" para probar la conexión

## Configuración Avanzada

### Ejecutar como Servicio (Opcional)

Para que el sistema se ejecute automáticamente al iniciar:

```bash
# Crear archivo de servicio
sudo nano /etc/systemd/system/papelera-inteligente.service
```

Contenido del archivo:
```ini
[Unit]
Description=Sistema de Papelera Inteligente
After=network.target

[Service]
Type=simple
User=pi
WorkingDirectory=/ruta/a/IoT-Group4
ExecStart=/usr/bin/python3 /ruta/a/IoT-Group4/PapeleraInteligente.py
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
# Habilitar y iniciar el servicio
sudo systemctl enable papelera-inteligente.service
sudo systemctl start papelera-inteligente.service
```

### Configuración de Red

Si quieres acceder al panel web desde otros dispositivos en la red:

1. Edita `papelera_api.py`:
```python
# Cambiar de:
app.run(host='0.0.0.0', port=5000, debug=True)

# Ya está configurado para aceptar conexiones externas
```

2. En `papeleraWeb.html`, cambia la URL de la API a la IP de tu Raspberry Pi:
```javascript
const [apiUrl, setApiUrl] = useState('http://192.168.1.XXX:5000');
```

## Solución de Problemas

### El sensor RFID no detecta tarjetas

- Verifica que el módulo esté conectado correctamente al I2C
- Ejecuta `sudo i2cdetect -y 1` para verificar que aparece en 0x28
- Asegúrate de que las tarjetas estén cerca del lector (máximo 5 cm)
- Verifica que el módulo esté alimentado correctamente

### El sensor ultrasónico no mide correctamente

- Verifica la conexión al pin GPIO 18
- Asegúrate de que no haya obstáculos entre el sensor y el fondo de la papelera
- Ajusta `DISTANCIA_VACIA` en el código si es necesario
- Limpia el sensor si está sucio

### La API no responde

- Verifica que el servidor esté ejecutándose: `ps aux | grep papelera_api`
- Comprueba que el puerto 5000 esté libre: `sudo netstat -tulpn | grep 5000`
- Revisa los logs del servidor para errores
- Verifica que las bases de datos existan en el directorio

### El panel web no carga datos

- Verifica que la API esté ejecutándose
- Comprueba la URL de la API en el panel web
- Abre la consola del navegador (F12) para ver errores
- Verifica que CORS esté habilitado en la API (ya está configurado)

### Error de permisos en I2C

```bash
# Agregar usuario al grupo i2c
sudo usermod -a -G i2c $USER
# Reiniciar sesión o ejecutar:
newgrp i2c
```

## Mantenimiento

### Respaldar Base de Datos

```bash
# Crear respaldo
cp papelera_inteligente.db papelera_inteligente_backup.db
cp reciclaje.db reciclaje_backup.db
```

### Limpiar Base de Datos (si es necesario)

```bash
# Eliminar bases de datos (se recrearán al ejecutar)
rm papelera_inteligente.db reciclaje.db
```

### Actualizar Puntos de Reciclaje Manualmente

Los puntos se actualizan automáticamente al iniciar el sistema. Si necesitas actualizarlos manualmente, simplemente reinicia `PapeleraInteligente.py`.

