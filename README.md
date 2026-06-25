# 🚀 ESP32 Master Guide — By Shrutesh

> A **bro-approved**, no-cap, beginner-to-pro repository for learning ESP32 from scratch.  
> Built with Arduino IDE / PlatformIO. Zero fluff. Just real code that works.

---

## 🧠 What's in This Repo?

| # | Project | What You'll Learn |
|---|---------|-------------------|
| 01 | [Blink LED](./examples/01_blink/) | GPIO Output, Timing |
| 02 | [Wi-Fi Connect](./examples/02_wifi_connect/) | Station Mode, IP Address |
| 03 | [Bluetooth Serial](./examples/03_bluetooth_serial/) | Classic BT, Serial Monitor |
| 04 | [MQTT Publish](./examples/04_mqtt_publish/) | IoT Messaging, Pub/Sub |
| 05 | [Deep Sleep](./examples/05_deep_sleep/) | Power Saving, Wake Sources |
| 06 | [ADC Sensor](./examples/06_adc_sensor/) | Analog Read, Voltage Divider |
| 07 | [PWM Servo](./examples/07_pwm_servo/) | LEDC PWM, Motor Control |
| 08 | [I2C OLED](./examples/08_i2c_oled/) | I2C Bus, SSD1306 Display |
| 09 | [Web Server](./examples/09_web_server/) | HTTP Server, Control via Browser |
| 10 | [OTA Update](./examples/10_ota_update/) | Over-the-Air Firmware Flash |

---

## ⚡ ESP32 Quick Pinout Reference

```
                    ┌──────────────────┐
               3.3V │ 3V3          GND │ GND
                EN  │ EN          GPIO23│ MOSI (SPI)
             GPIO36 │ VP          GPIO22│ I2C SCL
             GPIO39 │ VN          TX0  │ UART TX
             GPIO34 │ IO34        RX0  │ UART RX
             GPIO35 │ IO35        GPIO21│ I2C SDA
             GPIO32 │ IO32        GND  │ GND
             GPIO33 │ IO33        GPIO19│ MISO (SPI)
             GPIO25 │ IO25        GPIO18│ SCK (SPI)
             GPIO26 │ IO26        GPIO5 │ CS (SPI)
             GPIO27 │ IO27        GPIO17│ UART2 TX
             GPIO14 │ IO14        GPIO16│ UART2 RX
             GPIO12 │ IO12        GPIO4 │ ADC / DAC
              GPIO13│ IO13        GPIO2 │ Built-in LED ⚡
               GND  │ GND         GPIO15│
               VIN  │ VIN          SD1  │
                    └──────────────────┘
```

> 💡 **Bro Tip:** GPIO2 = Built-in LED on most ESP32 dev boards. GPIO34-39 are INPUT ONLY.

---

## 🛠️ Setup — Get Started in 5 Minutes

### Option A: Arduino IDE (Beginner Friendly)

1. Download [Arduino IDE](https://www.arduino.cc/en/software)
2. Go to `File → Preferences → Additional Board URLs` and paste:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
3. Go to `Tools → Board → Boards Manager` → Search `esp32` → Install **esp32 by Espressif Systems**
4. Select your board: `Tools → Board → ESP32 Dev Module`
5. Select Port: `Tools → Port → COM__ (or /dev/ttyUSB0)`
6. Hit Upload ⬆️

### Option B: PlatformIO (Pro Setup)

```bash
# Install PlatformIO CLI
pip install platformio

# Clone this repo
git clone https://github.com/YOUR_USERNAME/esp32-masterguide.git
cd esp32-masterguide/examples/01_blink

# Build and upload
pio run --target upload
```

---

## 📦 Required Libraries

Install these from Arduino Library Manager (`Sketch → Include Library → Manage Libraries`):

| Library | Purpose | Author |
|--------|---------|--------|
| `PubSubClient` | MQTT messaging | Nick O'Leary |
| `Adafruit SSD1306` | OLED display | Adafruit |
| `Adafruit GFX` | Graphics for OLED | Adafruit |
| `ArduinoJson` | JSON parsing | Benoit Blanchon |
| `AsyncTCP` | Async TCP for ESP32 | me-no-dev |
| `ESPAsyncWebServer` | Async HTTP server | me-no-dev |

---

## 📁 Repository Structure

```
esp32-masterguide/
│
├── 📁 examples/                  # All project examples
│   ├── 01_blink/
│   │   ├── 01_blink.ino          # Arduino sketch
│   │   └── README.md             # Project guide
│   ├── 02_wifi_connect/
│   ├── 03_bluetooth_serial/
│   ├── ...
│   └── 10_ota_update/
│
├── 📁 docs/                      # Documentation
│   ├── ESP32_Pinout.md
│   ├── Troubleshooting.md
│   └── Common_Errors.md
│
├── 📁 lib/                       # Shared helper library
│   └── ESP32Helper/
│       ├── ESP32Helper.h
│       └── ESP32Helper.cpp
│
├── 📁 assets/                    # Diagrams, images
│
├── .gitignore
├── LICENSE
└── README.md                     # You are here 📍
```

---

## 🔧 Troubleshooting

| Problem | Fix |
|---------|-----|
| Board not detected | Install [CP2102](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) or CH340 drivers |
| Upload failed | Hold BOOT button while uploading |
| WiFi not connecting | Double-check SSID/Password. 2.4GHz only! |
| Serial Monitor garbage | Set baud to `115200` |
| `esptool.py` timeout | Press EN button on board during upload |

---

## 📜 License

MIT License — use it, remix it, build something cool.

---

## 🙌 Author

**Shrutesh** — Engineering Student & IT Compliance Nerd  
*KLS Gogte Institute of Technology, Belagavi*  
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/YOUR_USERNAME)

---

> *"The best way to learn embedded systems is to break things and fix them. This repo will help you do both."* 🔥
