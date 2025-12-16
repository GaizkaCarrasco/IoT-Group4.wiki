# Hardware y Sensores

## Sensores Utilizados

### 1. Lector RFID/NFC WS1850S

**Especificaciones:**
- Protocolo de comunicación: I2C
- Dirección I2C: 0x28
- Tipo: Lector de tarjetas RFID/NFC pasivas
- Alcance: ~5 cm

**Función en el sistema:**
- Identificación única de usuarios mediante tarjetas RFID
- Lectura del UID (Unique Identifier) de cada tarjeta
- Validación mediante checksum para asegurar lectura correcta

**Conexión:**
- Conectado al bus I2C del Grove Base Hat
- Alimentación: 3.3V o 5V (según modelo)
- Pines: SDA y SCL del bus I2C

**Implementación:**
La clase `WS1850S` en el código maneja toda la comunicación con el módulo:
- Inicialización del chip
- Lectura de UID de tarjetas
- Manejo de errores y timeouts

### 2. Sensor Ultrasónico Grove Ultrasonic Ranger

**Especificaciones:**
- Tipo: Sensor de distancia por ultrasonidos
- Rango de medición: 2-400 cm (configurado para 0-12 cm)
- Precisión: ±1 cm
- Frecuencia: 40 kHz

**Función en el sistema:**
- Medición continua del nivel de llenado de la papelera
- Cálculo del porcentaje de capacidad (0% vacía, 100% llena)
- Detección de cambios en el nivel durante depósitos

**Conexión:**
- Pin digital GPIO 18 (D18) en Grove Base Hat
- Alimentación: 5V
- Señal: Digital (echo/trigger integrado)

**Calibración:**
- `DISTANCIA_VACIA = 12 cm`: Distancia cuando la papelera está vacía
- `DISTANCIA_LLENA = 0 cm`: Distancia cuando está completamente llena
- El porcentaje se calcula linealmente entre estos valores

### 3. Botón GPIO

**Especificaciones:**
- Tipo: Botón digital momentáneo
- Lógica: Pull-up interno (HIGH cuando no presionado, LOW cuando presionado)

**Función en el sistema:**
- Activación del sistema de registro
- El sistema solo funciona cuando el botón está presionado
- Previene registros accidentales

**Conexión:**
- Pin digital GPIO 5 (D5) en Grove Base Hat
- Un extremo a GPIO 5, otro a GND
- Pull-up interno activado

**Comportamiento:**
- Sistema inactivo cuando el botón no está presionado
- Sistema activo cuando el botón está presionado
- Si se suelta el botón durante un registro, se cancela

### 4. Pantalla LCD JHD1802

**Especificaciones:**
- Tipo: Display LCD alfanumérico
- Dimensiones: 16 columnas × 2 filas
- Protocolo: I2C (con adaptador)
- Retroiluminación: LED

**Función en el sistema:**
- Visualización de información al usuario en tiempo real
- Mensajes de estado del sistema
- Confirmación de registros
- Indicadores de progreso

**Conexión:**
- Conectado al bus I2C del Grove Base Hat
- Comparte el bus con el lector RFID
- Alimentación: 5V

**Mensajes mostrados:**
- "Sistema listo" / "Presiona boton" (inactivo)
- "Hola [Usuario]" / "Mantenla 5 seg" (tarjeta detectada)
- "Confirma: Xs" / "Nivel: X%" (confirmación en progreso)
- "Registrado!" / "[Usuario]" (depósito confirmado)

## Diagrama de Conexiones

```
                    Raspberry Pi
                    Grove Base Hat
                         │
        ┌────────────────┼────────────────┐
        │                │                │
     I2C Bus          GPIO 5          GPIO 18
        │                │                │
    ┌───┴───┐            │                │
    │       │            │                │
 RFID    LCD        Botón          Ultrasónico
WS1850S  JHD1802    (D5)           (D18)
(0x28)
```

## Requisitos de Alimentación

- Raspberry Pi: 5V/3A (alimentación estándar)
- Grove Base Hat: Alimentado por Raspberry Pi
- Sensores: Todos alimentados por Grove Base Hat (3.3V o 5V según modelo)

## Consideraciones de Hardware

1. **I2C Bus**: Asegúrate de que solo un dispositivo use la dirección 0x28 (RFID)
2. **GPIO**: Los pines GPIO 5 y 18 deben estar libres y configurados correctamente
3. **Distancia del sensor**: El sensor ultrasónico debe estar montado en la parte superior de la papelera, apuntando hacia abajo
4. **RFID**: El lector debe estar accesible para que los usuarios puedan acercar sus tarjetas fácilmente

