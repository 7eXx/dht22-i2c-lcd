# DHT22 with I2C Display on ESP32
This project demonstrates how to read temperature and humidity data from a DHT22 sensor and display it on an I2C OLED display using an ESP32 microcontroller.

## Precheck
Create the secrets.h file in the same directory as the sketch and add the following content:
```cpp
#ifndef SECRETS_H

#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"

#endif
```

## Components Required
- ESP32 development board
- DHT22 temperature and humidity sensor
- I2C OLED display (e.g., SSD1306)
- Jumper wires
- Breadboard (optional)
- Power supply (USB or battery)

## Wiring

| Component | Component pin | ESP32 pin | Notes |
|---|---|---|---|
| DHT22 | VCC | 3V3 | Power the sensor from 3.3 V |
| DHT22 | DATA | GPIO 4 | Matches `DHTPIN` in `sensorManager.cpp`; use a 4.7 kΩ–10 kΩ pull-up to 3V3 if your module does not include one |
| DHT22 | NC | — | Not connected |
| DHT22 | GND | GND | Common ground |
| I2C OLED display | VCC | 3V3 | |
| I2C OLED display | GND | GND | Common ground |
| I2C OLED display | SDA | GPIO 21 | Default `Wire` SDA pin on most ESP32 boards |
| I2C OLED display | SCL | GPIO 22 | Default `Wire` SCL pin on most ESP32 boards |
| I2C OLED display | RES/RST | — | Not connected; `OLED_RESET` is set to `-1` in `displayManager.cpp` |

> **Notes:**
> - DHT22 pin order varies between bare sensors and breakout modules. Check the labels printed on your module before wiring.
> - The sketch uses the default ESP32 I2C pins (GPIO 21/22) and I2C address `0x3C`. If your board uses different I2C pins, call `Wire.begin(sda, scl)` with the correct pins before `setupDisplay()`.
> - Some displays use I2C address `0x3D` instead of `0x3C`; change the address in `setupDisplay()` if the display is not detected.

## Circuit Diagram
![Circuit Diagram](./dht22-i2c-lcd_bb.png)

## Libraries Required
- `Adafruit_Sensor` for sensor data handling
- `DHT` for DHT22 sensor
- `Wire` for I2C communication
- `Adafruit_GFX` for graphics support
- `Adafruit_SSD1306` for OLED display
- `ArduinoJson` for StaticJsonDocument
