# 🌱 Smart Irrigation System Using Arduino

## 📌 Project Overview

The **Smart Irrigation System** is an Arduino-based automatic irrigation project designed to monitor soil moisture and rain conditions. It automatically controls a water pump based on soil moisture levels and rain detection to reduce unnecessary water consumption.

The system also includes an IR-based detection alert, buzzer notification, LED indicators, and a 16×2 I2C LCD display for real-time monitoring.

## ✨ Features

- 🌱 Real-time Soil Moisture Monitoring
- 🌧️ Rain Detection System
- 💧 Automatic Water Pump Control
- 🔘 Manual Pump Enable Switch
- 📟 16×2 I2C LCD Display
- 🚨 IR Sensor-Based Detection
- 🔔 Buzzer Alert System
- 💡 LED Status Indicators
- 🖥️ Serial Monitor Output

## 🛠️ Hardware Components

| S.No | Component | Quantity |
|---|---|---|
| 1 | Arduino Uno | 1 |
| 2 | Soil Moisture Sensor | 1 |
| 3 | Rain Sensor | 1 |
| 4 | IR Sensor | 1 |
| 5 | 16×2 I2C LCD Display | 1 |
| 6 | Relay Module | 1 |
| 7 | DC Water Pump | 1 |
| 8 | Buzzer | 1 |
| 9 | LEDs | 3 |
| 10 | Switch | 1 |
| 11 | Jumper Wires | As required |

## 🔌 Pin Configuration

| Arduino Pin | Component |
|---|---|
| A0 | Soil Moisture Sensor |
| A1 | Rain Sensor |
| D3 | IR Sensor |
| D4 | Manual Switch |
| D9 | Relay Module |
| D12 | Motor LED |
| D5 | Buzzer |
| D8 | IR LED |
| D2 | Moisture OK LED |
| A4 | LCD SDA |
| A5 | LCD SCL |

## ⚙️ Working Principle

1. The soil moisture sensor continuously monitors soil moisture levels.
2. The rain sensor detects rain conditions.
3. Arduino processes the sensor readings.
4. If the soil is dry, rain is not detected, and the pump enable switch is ON, the water pump automatically starts.
5. When the conditions are not satisfied, the pump turns OFF.
6. The LCD displays soil moisture percentage, rain status, and motor status.
7. The IR sensor detects objects and activates the buzzer alert for approximately 2 seconds.

## 🧠 Automatic Irrigation Logic

The water pump turns ON when all three conditions are satisfied:

- Pump Enable Switch = ON
- Soil Moisture ≤ 35%
- Rain Sensor Value ≥ 500

Otherwise, the water pump remains OFF.

## 📟 LCD Display

Example output:

```text
Soil:25% DRY
R:NO M:ON
```

| Display | Description |
|---|---|
| DRY | Low soil moisture |
| OK | Moderate soil moisture |
| WET | High soil moisture |
| R:YES | Rain detected |
| R:NO | No rain detected |
| M:ON | Water pump running |
| M:OFF | Water pump stopped |

## 💻 Software Requirements

- Arduino IDE
- Arduino C/C++
- LiquidCrystal_I2C Library
- Wire Library

## 📚 Required Libraries

```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
```

## 🚀 Installation & Setup

1. Clone or download this repository.
2. Open `smart_irrigation.ino` in Arduino IDE.
3. Install the LiquidCrystal_I2C library.
4. Connect the sensors and components according to the pin configuration.
5. Select Arduino Uno in Arduino IDE.
6. Select the correct COM port.
7. Upload the program to Arduino Uno.
8. Monitor the LCD and Serial Monitor output.

## 🌍 Applications

- Smart Agriculture
- Home Gardening
- Greenhouse Irrigation
- Automated Plant Watering
- Small-Scale Farming

## ⭐ Advantages

- Reduces unnecessary water usage.
- Automates irrigation operations.
- Monitors soil moisture continuously.
- Prevents watering when rain is detected.
- Reduces manual monitoring.
- Provides real-time system status.

## 🔮 Future Enhancements

- ESP8266 / ESP32 Wi-Fi Connectivity
- Mobile Application Monitoring
- Cloud Database Integration
- Real-Time Sensor Data Visualization
- Remote Pump Control
- Historical Sensor Data Analysis

## 👨‍💻 Technologies Used

- Arduino Uno
- Embedded C/C++
- Arduino IDE
- Sensor Interfacing
- Automation Systems

## 📌 Project Status

**Working Prototype**

## 📄 License

This project is available for educational and learning purposes.
