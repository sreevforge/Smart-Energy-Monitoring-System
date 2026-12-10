# Smart Energy Monitoring System

An IoT-based Smart Energy Monitoring System using ESP32 to monitor electricity consumption, calculate energy usage, estimate electricity bills, and provide remote monitoring through the Blynk IoT platform.

## 1. Project Overview

The Smart Energy Monitoring System is designed to monitor electrical parameters and track energy consumption in real time.

The system uses an ESP32 microcontroller to measure voltage and current, calculate power and energy consumption, and estimate electricity bills. The measured values are displayed on an OLED screen and transmitted to the Blynk IoT dashboard through Wi-Fi.

The system also supports remote relay control, bill prediction, and electricity bill alerts.

## 2. Objectives

- Monitor voltage and current.
- Calculate electrical power and energy consumption.
- Display real-time readings.
- Monitor energy consumption remotely.
- Calculate estimated electricity bills.
- Predict monthly electricity expenses.
- Control connected electrical loads using a relay.
- Generate alerts when electricity expenses exceed a specified limit.

## 3. Main Features

- Real-time voltage monitoring.
- Current monitoring.
- Power calculation.
- Energy consumption measurement in kWh.
- Electricity bill calculation in Indian Rupees.
- 30-day electricity bill prediction.
- OLED display monitoring.
- Blynk IoT dashboard integration.
- Remote relay control.
- Electricity bill threshold notification.
- Energy data storage using ESP32 Preferences.

## 4. Hardware Components

- ESP32 Development Board
- Voltage Sensor
- Current Sensor
- SSD1306 OLED Display (128×64)
- Relay Module
- Connecting Wires
- Power Supply

*Note: Confirm the exact sensor models and ratings based on the hardware used in the prototype.*

## 5. Software Requirements

- Arduino IDE
- ESP32 Board Package
- Blynk IoT Platform
- EmonLib
- U8g2 Library
- WiFi Library
- Wire Library
- ESP32 Preferences

## 6. Pin Configuration

| Component | ESP32 Pin |
|---|---|
| Voltage Sensor | GPIO 35 |
| Current Sensor | GPIO 34 |
| Relay Module | GPIO 33 |
| OLED SDA | GPIO 21 |
| OLED SCL | GPIO 22 |

## 7. Working Principle

1. The ESP32 connects to the Wi-Fi network.
2. Voltage and current sensors provide electrical measurements.
3. EmonLib calculates RMS voltage, RMS current, and apparent power.
4. The ESP32 calculates energy consumption in kWh.
5. Electricity charges are estimated using the configured tariff.
6. The OLED displays electrical measurements and billing information.
7. The Blynk dashboard receives real-time monitoring data.
8. Users can control the relay remotely through Blynk.
9. An alert is generated when the calculated bill exceeds ₹200.
10. Energy consumption data is periodically saved in ESP32 memory.

## 8. Blynk IoT Dashboard

The project uses the following virtual pins:

| Virtual Pin | Function |
|---|---|
| V0 | Voltage |
| V1 | Current |
| V2 | Power |
| V3 | Energy Consumption |
| V4 | Relay Control |
| V5 | Electricity Bill |
| V6 | Energy Reset |
| V7 | Predicted Bill |

## 9. Electricity Bill Calculation

The system calculates the electricity bill using:

**Electricity Bill = Energy Consumption × Electricity Rate**

The current firmware uses a configurable rate of ₹6 per kWh.

The predicted bill estimates the 30-day expense based on the energy usage observed so far.

## 10. Installation and Setup

1. Install Arduino IDE.
2. Install ESP32 board support.
3. Install the required libraries.
4. Configure your Blynk IoT template and device.
5. Configure Wi-Fi credentials securely.
6. Connect the sensors, OLED display, and relay.
7. Upload the Arduino program to ESP32.
8. Configure the Blynk dashboard.
9. Start monitoring energy consumption.

**Security:** Never publish Wi-Fi passwords or Blynk authentication tokens in a public repository. Use private local configuration for credentials. Rotate any credentials that have already been exposed.

## 11. Applications

- Home energy monitoring.
- Electricity consumption tracking.
- Smart home automation.
- Energy management systems.
- Educational IoT projects.

## 12. Future Enhancements

- Historical energy consumption graphs.
- Daily and monthly usage reports.
- Advanced electricity bill prediction.
- Improved energy analytics.
- Mobile notification enhancements.
- Multiple appliance monitoring.

## 13. Project Repository

GitHub: https://github.com/sreevforge/Smart-Energy-Monitoring-System

## 14. Author

**Sreevforge**

GitHub: https://github.com/sreevforge

---

*Developed as an educational IoT-based Smart Energy Monitoring System project.*
