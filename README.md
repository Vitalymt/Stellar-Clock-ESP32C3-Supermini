# Stellar Clock

An autonomous desk clock that syncs itself and measures the room climate.

ESP32-C3 SuperMini with a vertical OLED display, NTP time sync over Wi-Fi, and a BME280 sensor for temperature, humidity, and pressure. Li-Ion battery with USB-C charging. All firmware in C++. No cloud, no app — just plug in and it works.

---

![Stellar Clock](assets/stellar_clock_lifestyle.png)

## Features

- NTP time sync over Wi-Fi (UTC+3 Moscow)
- Display: HH / MM / DD.MM / T°C / H% / P mmHg
- BME280 sensor (temperature + humidity + pressure) or BMP280 (without humidity) — auto-detection by sensor ID
- Blinking separator dots (update twice per second)
- LED beacon on GPIO 0
- Battery-powered, USB-C charging

## Components

| Component | Description | Interface |
|-----------|-------------|-----------|
| ESP32-C3 SuperMini | Microcontroller, Wi-Fi | — |
| SSD1306 128x32 | OLED display | I2C (0x3C) |
| BME280 / BMP280 | Temperature, humidity, pressure | I2C (0x76/77) |
| SHT31 | Temperature + humidity (v1) | I2C (0x44) |
| TP4056 | Li-Ion charging, USB-C | — |
| Li-Ion battery | Power | — |
| LED + resistor | Beacon | GPIO 0 |
| Switch | Power line break | — |

## Pinout

```
I2C bus:
  SDA → GPIO8
  SCL → GPIO9

LED beacon:
  GPIO0 → resistor → LED → GND

Power:
  Battery → TP4056 → Switch → 5V/GND ESP32
```

## Circuit

![Circuit diagram](docs/diagram.svg)

## Build Instructions

**Requirements:**
- VSCode + PlatformIO IDE extension
- Python 3.x (needed for PlatformIO)

**Steps:**

1. Clone the repository:
   ```bash
   git clone https://github.com/Vitalymt/Stellar-Clock-ESP32C3-Supermini.git
   cd Stellar-Clock-ESP32C3-Supermini/stellar-clock
   ```

2. Open the `stellar-clock/` folder in VSCode.

3. In `src/StellarClock_v5.ino`, replace:
   ```cpp
   const char* WIFI_SSID     = "Your_WiFi";      // your Wi-Fi network name
   const char* WIFI_PASSWORD = "Your_Password";  // Wi-Fi password
   const long  GMT_OFFSET    = 3L * 3600L;       // UTC offset in seconds (UTC+3 = 10800)
   ```

4. Connect ESP32-C3 via USB, set port in `platformio.ini` if needed:
   ```ini
   upload_port = /dev/ttyUSB0   ; Linux
   upload_port = COM13          ; Windows
   ```

5. **PlatformIO -> Upload** (or `pio run --target upload`).

## Versions

| Version | File | Sensor | Display | Time |
|---------|------|--------|---------|------|
| v5 (current) | StellarClock_v5 | BME280 | SSD1306 | NTP |
| Celsius (v1) | Celsius | SHT31 | SSD1306 | NTP |

## Links

- [ESP32-C3 SuperMini](https://www.espressif.com/en/products/socs/esp32-c3) — microcontroller
- [PlatformIO](https://platformio.org/) — build framework
- [BME280 datasheet](https://www.bosch-sensortec.com/products/environmental-sensors/humidity-sensors-bme280/) — sensor documentation

## Contact

- Telegram: [@hitdata](https://t.me/hitdata)

## License

MIT
