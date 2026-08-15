# Smart Crop Prediction and Monitoring System 🌱

> **Project Status: Ongoing 🚧**

An IoT-based smart agriculture project focused on monitoring soil and environmental parameters and using the collected data for crop prediction.

## 📌 Project Overview

This project integrates soil sensing, embedded systems, cloud connectivity, and machine learning for smart agriculture applications.

The current system architecture uses a **7-in-1 soil sensor** to acquire agricultural parameters. The sensor communicates through **RS485**, which is interfaced through an **RS485-to-TTL converter** with an **Arduino UNO**. The Arduino communicates with an **ESP32**, and the ESP32 provides wireless connectivity to **Firebase Realtime Database**.

The collected parameters are intended to support a machine-learning-based crop prediction workflow, with results displayed through a web application.

## 🏗️ System Architecture

![System Architecture](images/system-architecture.png)

## 🔄 Current Workflow

```text
7-in-1 Soil Sensor
        │
        │ RS485
        ▼
RS485-to-TTL Converter
        │
        ▼
Arduino UNO
        │
        │ UART
        ▼
ESP32
        │
        │ Wi-Fi
        ▼
Firebase Realtime Database
        │
        ├──► Web Application / Dashboard
        │
        └──► Crop Prediction Workflow
```

## 🔧 Hardware Used

- 7-in-1 Soil Sensor
- RS485-to-TTL Converter
- Arduino UNO
- ESP32
- Breadboard
- 12 V Power Supply
- Jumper Wires

## 📊 Parameters Considered

The project currently focuses on the following parameters:

- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- pH
- Soil Temperature
- Soil Humidity
- Rainfall

## 🧪 Experimental Setup

![Experimental Setup](images/experimental-setup.png)

## 🌱 7-in-1 Soil Sensor

![Soil Sensor](images/soil-sensor.png)

## 🔌 Arduino UNO

![Arduino UNO](images/arduino-uno.png)

## 📡 RS485-to-TTL Interface

![RS485-to-TTL Converter](images/rs485-to-ttl-converter.png)

## 📶 ESP32 Reference

### ESP32 Pinout

![ESP32 Pinout](images/esp32-pinout.png)

### ESP32 GPIO Pinout

![ESP32 GPIO Pinout](images/esp32-gpio-pinout.png)

### ESP32 ADC Pinout

![ESP32 ADC Pinout](images/esp32-adc-pinout.png)

## 🔥 Firebase Realtime Database

The ESP32 provides wireless connectivity for transferring project data to Firebase Realtime Database.

![Firebase Realtime Database](images/firebase-realtime-database.png)

## 🖥️ Web Application Output

The web application is intended to present the monitored parameters and crop prediction result.

![Web Application Output](images/webapp-output.png)

## 📁 Repository Structure

```text
Smart-Crop-Prediction-and-Monitoring-System/
│
├── README.md
├── .gitignore
│
├── docs/
│   └── README.md
│
└── images/
    ├── system-architecture.png
    ├── experimental-setup.png
    ├── soil-sensor.png
    ├── esp32-pinout.png
    ├── esp32-gpio-pinout.png
    ├── esp32-adc-pinout.png
    ├── arduino-uno.png
    ├── rs485-to-ttl-converter.png
    ├── firebase-realtime-database.png
    └── webapp-output.png
```

## 🚧 Project Status

This is an ongoing project. The repository currently documents the available hardware setup, communication architecture, cloud database integration, and application output.

Source code and additional modules will be added as development progresses.

## 🚀 Planned Enhancements

- Long-range LoRa communication
- Remote monitoring
- Fertilizer recommendation
- Improved crop prediction workflow
- Additional sensor integration
- Real-time alerts
- Further web application improvements

## 👨‍💻 Author

**Kishore Kumar**

Final-Year Electronics and Instrumentation Engineering  
Madras Institute of Technology, Anna University

---

⭐ If you find this project interesting, consider starring the repository.
