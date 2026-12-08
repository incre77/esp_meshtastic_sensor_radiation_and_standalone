<img width="640" height="361" alt="image" src="https://github.com/user-attachments/assets/463ecfa1-f7f5-44f3-bedf-069f63d54108" />

# esp_meshtastic_sensor_radiation_and_standalone
Esp32 meshtastic sensor radiation and standalone

Texto escrito por el autor:
---------------------------
Este proyecto utiliza un contando geiger que encontre barato en aliexpress en un sensor meshtastic o un detector con pantalla en funcion de la posicion de un interruptor.

En sensor modo sensor lo que hace es emular un dispositivo geiger que esta soportado de meshtastic desde el principio.
<img width="860" height="449" alt="Captura desde 2026-12-08 15-29-49" src="https://github.com/user-attachments/assets/9ec557a5-f47b-4e8b-a779-3eeafbbdee44" />

He añadidio una exportacion del proyecto easyeda asi como loso archivos gerbers por si quiere hacer la suya.
<img width="1055" height="587" alt="Captura desde 2026-12-08 14-10-21" src="https://github.com/user-attachments/assets/f5a8f81d-d16b-4084-9b22-4902bcca73b6" />
<img width="920" height="799" alt="Captura desde 2026-12-08 14-11-47" src="https://github.com/user-attachments/assets/b96c4405-1441-4db1-aa0f-aff401a8415b" />
<img width="1039" height="779" alt="Captura desde 2026-12-08 14-11-05" src="https://github.com/user-attachments/assets/06f35540-0659-4b58-a87b-d9b8e904de6b" />
<img width="920" height="799" alt="Captura desde 2026-12-08 14-11-19" src="https://github.com/user-attachments/assets/b94c89e0-f02d-47aa-9192-018e6e097594" />

Texto generado por la IA a partir del codigo INO:
-------------------------------------------------
# Geiger Counter – ESP32

Sistema de monitorización de radiación basado en ESP32, diseñado para medir pulsos procedentes de un detector Geiger y proporcionar lecturas de radiación en µSv/h.

El dispositivo dispone de dos modos de funcionamiento automáticos: visualización local mediante pantalla OLED y funcionamiento como sensor esclavo I²C, permitiendo integrar las mediciones en sistemas externos como Meshtastic.

## Características principales

- Medición de pulsos mediante interrupciones hardware.
- Cálculo de tasa de dosis en µSv/h.
- Ventana de medición de 30 segundos.
- Promediado de las mediciones para estabilizar las lecturas.
- Pantalla OLED SSD1306 de 128 × 64 píxeles.
- Animación gráfica de un símbolo de radiactividad.
- Histograma de actividad de los últimos 30 segundos.
- Comunicación I²C en modo esclavo.
- Compatibilidad de integración con Meshtastic mediante un sensor externo.
- Gestión automática de los modos de funcionamiento según la presencia de una pantalla OLED.
- Gestión de alimentación de periféricos mediante MOSFET.

## Hardware

El proyecto está diseñado para funcionar con un microcontrolador ESP32 compatible con los GPIO utilizados en el firmware.

### Componentes

- ESP32.
- Detector Geiger con salida de pulsos digitales.
- Pantalla OLED SSD1306 I²C (opcional).
- MOSFET para controlar la alimentación de periféricos.
- Dispositivo receptor I²C compatible, como un nodo Meshtastic.

## Conexiones

| Señal | GPIO ESP32 | Descripción |
|---|---:|---|
| Salida Geiger | GPIO 4 | Entrada de pulsos |
| Control MOSFET | GPIO 3 | Activación de alimentación |
| SDA | GPIO 8 | Bus I²C |
| SCL | GPIO 9 | Reloj I²C |

### Direcciones I²C

| Dispositivo | Dirección |
|---|---|
| Pantalla OLED SSD1306 | `0x3C` |
| Sensor Geiger (esclavo) | `0x66` |

La pantalla OLED es opcional. Durante el arranque, el firmware comprueba si existe un dispositivo en la dirección `0x3C`.

- Si detecta una pantalla OLED, activa el modo de visualización.
- Si no detecta ninguna pantalla, configura el bus como esclavo I²C en la dirección `0x66`.

## Modos de funcionamiento

### 1. Modo pantalla OLED

Cuando se detecta una pantalla SSD1306, el dispositivo funciona como monitor local de radiación.

La pantalla muestra:

- Tasa de dosis estimada en µSv/h.
- Número de pulsos acumulados.
- Promedio de los últimos 30 segundos.
- Icono animado de radiactividad.
- Gráfico de actividad de los últimos 30 segundos.

El gráfico representa la cantidad de pulsos registrados durante cada segundo de la ventana de medición.

### 2. Modo sensor I²C

Cuando no se detecta la pantalla OLED, el dispositivo cambia automáticamente a modo esclavo I²C.

En este modo:

1. Activa el detector y comienza una ventana de medición de 30 segundos.
2. Cuenta los pulsos recibidos.
3. Calcula la tasa de dosis estimada.
4. Actualiza el registro de datos I²C.
5. Desactiva la alimentación controlada mediante el MOSFET.
6. Entra en una fase de espera de hasta 60 minutos.
7. Si recibe una petición de datos I²C, interrumpe la espera y vuelve a iniciar el ciclo de medición.

Este funcionamiento permite reducir el consumo energético cuando el dispositivo trabaja de forma autónoma.

## Cálculo de radiación

El firmware utiliza dos factores de conversión configurables:

```cpp
#define TICFACTOR 1.8
#define TICFACTOR2 0.006
```

En el modo I²C, el cálculo se realiza de la siguiente manera:

```cpp
float valorReal = (float)tics_acumulados * 2.0 * TICFACTOR;
```

En el modo OLED:

```cpp
float uSvh = (float)suma_30s * 2.0 * TICFACTOR2;
```

El factor de conversión debe ajustarse al tubo Geiger y a la electrónica de detección utilizados.

**Importante:** los factores de conversión son parámetros de calibración. Las lecturas son estimaciones y no sustituyen a un instrumento de medida calibrado y certificado.

## Protocolo de comunicación I²C

El dispositivo trabaja como esclavo I²C con dirección:

```text
0x66
```

El firmware implementa dos tipos de respuesta:

### Identificación del dispositivo

Cuando el maestro solicita los registros `0x00` o `0x01`, el dispositivo responde con:

```text
0x7D
```

### Lectura de datos

Para el resto de registros, devuelve tres bytes:

| Byte | Contenido |
|---|---|
| 0 | Identificador / reservado (`0x00`) |
| 1 | Byte alto del valor de radiación |
| 2 | Byte bajo del valor de radiación |

El valor se transmite como un entero de 16 bits, con el resultado multiplicado por 10.

Para reconstruir el valor:

```cpp
uint16_t raw = (data[1] << 8) | data[2];
float radiacion = raw / 10.0;
```

Por ejemplo:

```text
Dato recibido: 0x00 0x00 0x9B

Valor entero: 155
Radiación: 15.5 µSv/h
```

El valor inicial del buffer es `15.5 µSv/h` hasta que se completa la primera medición.

## Parámetros configurables

| Parámetro | Valor | Función |
|---|---:|---|
| `VENTANA_MS` | 30000 ms | Duración de la medición |
| `VENTANA_PAUSA` | 3600000 ms | Tiempo máximo de espera |
| `I2C_ADDR_SLAVE` | `0x66` | Dirección I²C |
| `PINTIC` | GPIO 4 | Entrada de pulsos |
| `MOSFET_PIN` | GPIO 3 | Control de alimentación |
| `TICFACTOR` | 1.8 | Factor de conversión I²C |
| `TICFACTOR2` | 0.006 | Factor de conversión OLED |

## Dependencias

El firmware utiliza las siguientes bibliotecas:

- Arduino.h
- Wire.h
- Adafruit GFX Library
- Adafruit SSD1306
- esp_bt.h
- esp_sleep.h
- WiFi.h

## Instalación y compilación

1. Instala Arduino IDE o PlatformIO.
2. Instala el soporte para la placa ESP32 correspondiente.
3. Instala las bibliotecas Adafruit GFX y Adafruit SSD1306.
4. Configura los pines según el hardware utilizado.
5. Carga el firmware en el ESP32.

## Consumo energético

El modo I²C está diseñado para reducir el consumo mediante ciclos de actividad y espera.

Durante la espera se apaga la alimentación controlada por el MOSFET. El microcontrolador, sin embargo, permanece ejecutando un bucle de espera; no utiliza actualmente los modos de suspensión profunda (*Deep Sleep*) de ESP32.

## Licencia

Este proyecto se distribuye bajo los términos de la licencia indicada en el archivo `LICENSE` del repositorio.

Consulta dicho archivo antes de utilizar, modificar o redistribuir el código.

## Contribuciones

Las sugerencias, mejoras y correcciones son bienvenidas, respetando siempre las condiciones de licencia del proyecto.
