# Smart Crop Prediction and Monitoring System

**Project status: Ongoing**

An IoT soil monitoring prototype with a planned crop prediction stage. This repository currently documents the hardware setup and system concept; it does not include firmware, dashboard source, a dataset, an ML model, or validated prediction results.

## System overview

The documented data path is a 7-in-1 soil sensor over RS485/Modbus, an RS485-to-TTL interface, Arduino UNO, ESP32 Wi-Fi connection, and Firebase Realtime Database. A web dashboard and crop prediction stage are shown as downstream functions. Without the source files, this diagram describes the intended architecture and does not prove that each stage is operational.

![System data flow](images/system-architecture.svg)

## Hardware setup

![Experimental setup](images/experimental-setup.png)

The setup photo is the project-specific hardware evidence. Component and pinout reference pictures are omitted from the README.

### UART voltage levels

An Arduino UNO uses 5 V logic and ESP32 GPIO is 3.3 V. If the UNO TX line drives an ESP32 RX pin, use a voltage divider or level shifter. The published setup image does not clearly establish the UART level conversion; confirm and document the actual wiring before operating the connection.

The current design places the UNO between the Modbus sensor and the ESP32. The repository does not document why the UNO is needed; an ESP32 with a suitable RS485 transceiver could potentially handle both sensor polling and Wi-Fi.

## Sensor fields and data meaning

The 7-in-1 sensor reports soil moisture, soil temperature, electrical conductivity (EC), pH, nitrogen (N), phosphorus (P), and potassium (K). It does not measure rainfall.

- Use **soil moisture** for the probe’s moisture reading. Do not label it as atmospheric relative humidity or substitute it for an air-humidity feature without a documented conversion and model justification.
- The rainfall value shown in the dashboard capture has no documented source in this repository. It is not a reading from the 7-in-1 sensor.
- If a crop model expects different units or features, document the source, units, and any transformation for each input.

## Communication and data format

The repository does not include the firmware or protocol configuration needed to reproduce the data path. These details are therefore not specified here:

- Modbus baud rate, parity, slave address, function codes, register addresses, scaling, and units
- Arduino-to-ESP32 UART baud rate, pin mapping, and level shifting
- Firebase path/schema, update cadence, and access rules

Do not commit Wi-Fi passwords, service account credentials, or other privileged secrets. Firebase database rules have not been audited as part of this repository review; verify them in the Firebase console and restrict read/write access to authorized users/devices.

## Current implementation evidence

| Stage | Evidence in this repository | Status |
|---|---|---|
| Hardware setup | Experimental setup photo | Partial; no reproducible wiring details |
| Sensor/Modbus reading | No sketch, register map, or sample log | Not reproducible from this repository |
| Firebase upload | Database screenshot exists in the repo; rules are not audited | Upload not independently verified |
| Web dashboard | Output screenshot (shown below) | Separate capture; values do not match the database screenshot |
| Crop prediction | No notebook, dataset, model, or evaluation | Not demonstrated |

The dashboard and database captures are from different test runs and are not presented as one matching test. No model accuracy or prediction result is claimed.

![Web dashboard output](images/webapp-output.png)

*Dashboard capture from a separate test run; its values do not match the database screenshot.*

## Limitations and future work

- Publish the Arduino and ESP32 source, dashboard source, and a small sample CSV with sensitive credentials excluded.
- Add the Modbus register map, units/scaling, serial settings, and Firebase schema.
- Reconcile the dashboard fields with sensor data; document the rainfall source and rename “Humidity” to “Soil moisture” when that is the actual input.
- Publish the model notebook, dataset source, train/test method, evaluation metrics, and reproducible results before claiming crop prediction performance.
- Add a matching, timestamped sensor/database/dashboard demonstration and a short video.
- Explore LoRa communication, alerts, and fertilizer recommendations after the current data path is reproducible.

## Author

Kishore Kumar  
Final-Year Electronics and Instrumentation Engineering  
Madras Institute of Technology, Anna University
