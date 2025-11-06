# Fly Mouse: Wireless Motion-Controlled Human-Computer Interface

## Overview  
**Fly Mouse** is a **wireless, motion-controlled input device** that enables **cursor control, left/right clicks, and media interactions** through real-time hand motion and finger gesture sensing.  
It uses an **ESP32 microcontroller**, **MPU6050 IMU**, and **flex sensors** to interpret hand orientation and finger bends, sending corresponding mouse actions to a computer via **Bluetooth Low Energy (BLE)**.

This project demonstrates how embedded motion sensing and wireless communication can create an intuitive, touch-free human-computer interface ideal for presentations, gaming, and accessibility use cases.

---

## Key Features

- **Motion-Based Cursor Control:**  
  - The **MPU6050** measures hand orientation (pitch, roll, yaw).  
  - The ESP32 translates this motion into pointer movements.

- **Finger-Based Click Detection:**  
  - **Flex sensors** detect finger bends to simulate **left** and **right** clicks.

- **Wireless Communication:**  
  - The ESP32 sends mouse control data via **Bluetooth Low Energy (BLE)** to the host computer.  
  - No USB cable needed - operates completely wirelessly.

- **Low Latency and Compact Design:**  
  - BLE ensures smooth and fast response.  
  - Small form factor suitable for glove-based or handheld use.

---

## System Components

| Component | Function |
|------------|-----------|
| **ESP32** | Main microcontroller for processing sensor data and BLE communication |
| **MPU6050** | Provides 3-axis gyroscope and accelerometer data for motion tracking |
| **Flex Sensors** | Measure finger bending to trigger mouse clicks |
| **Power Source** | Li-ion or Li-Po battery powering the ESP32 |
| **BLE Interface** | Wireless communication to computer for cursor and click signals |

---

## Working Principle

1. **Orientation Detection:**  
   The MPU6050 continuously measures angular rotation and acceleration.  
   These readings are filtered and mapped to control the cursor’s movement on screen.

2. **Click Recognition:**  
   Flex sensor values determine whether a finger is bent beyond a threshold.  
   - Index finger bend -> **Left click**  
   - Middle finger bend -> **Right click**

3. **Wireless Data Transmission:**  
   The ESP32 encodes the processed data and sends mouse commands to the connected device via BLE.

---

## Files and Folders

- `Electronics/`  
  - `esp32.ino` -> Arduino code for sensor processing and BLE mouse control  
  - `Schematic Fly-Mouse.pdf` -> Circuit schematic diagram  

- `Working Prototype/`  
  - Prototype images and demonstration videos  

- `README.md` -> Project documentation (this file)

---

## Applications

- **Touch-Free Computer Control**
- **Presentation Navigation**
- **Gaming & Media Control**
- **Assistive Technology for Accessibility**

---

## Resources

- [Arduino ESP32 Core](https://github.com/espressif/arduino-esp32)  
- [MPU6050 Library](https://github.com/jrowberg/i2cdevlib/tree/master/Arduino/MPU6050)  
- [BLE Mouse Library](https://github.com/T-vK/ESP32-BLE-Mouse)

---

## About  
**Fly Mouse** demonstrates how embedded motion sensors and BLE connectivity can create a natural, wireless way to interact with computers.  
It merges **embedded electronics** and **human-computer interaction** into a compact, low-cost, and practical design.
