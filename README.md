# ESP32-Based Multi-Parameter Health Monitoring System

An ESP32-based health monitoring prototype designed to measure multiple health and environmental parameters in real time.

## Problem

Monitoring multiple health parameters using separate devices can be inconvenient. This project integrates multiple sensors with an ESP32 to collect, process, and display health-related information through a single system.

## System Overview

The ESP32 collects data from multiple sensors, including a heart rate and SpO₂ sensor, temperature sensor, motion sensor, and pressure sensor.

The collected data is processed and made available through:
- OLED display for local monitoring.
- Wi-Fi-enabled web dashboard for remote monitoring.
- Sensor-based health insights and suggestions.

## Hardware

<img width="788" height="535" alt="Screenshot 2026-12-08 024949" src="https://github.com/user-attachments/assets/2b47cf8f-42fd-47e7-82e3-5ba38198579d" />



## Working Principle

1. **Initialization:** ESP32 initializes the connected sensors and I²C communication.
2. **Sensor Data Acquisition:** Sensors collect heart rate, SpO₂, temperature, motion, and pressure readings.
3. **Data Processing:** ESP32 processes the received readings.
4. **Health Analysis:** Processed readings are evaluated to generate relevant health insights.
5. **Display:** OLED displays sensor readings locally.
6. **Wi-Fi Communication:** ESP32 sends data to a web dashboard for remote monitoring.

### Dashboard

<img width="897" height="385" alt="image" src="https://github.com/user-attachments/assets/0cb27070-edef-42d3-88d6-cd1757b1d3c6" />

### Working Flowchart

<img width="741" height="742" alt="image" src="https://github.com/user-attachments/assets/fbcadf35-09c2-474f-a0db-1e47437a833b" />

## Pin Configuration

The sensor modules and OLED display share the ESP32's I²C communication interface.

<img width="827" height="343" alt="Screenshot 2026-12-08 025058" src="https://github.com/user-attachments/assets/31f3f884-55a0-45e4-96f9-ada9859b284b" />


## Block Diagram Of The Proposed System
<img width="721" height="502" alt="image" src="https://github.com/user-attachments/assets/751ae51e-190e-406a-b7aa-3ea5c8fb2adf" />

## Hardware Prototype

**Complete Hardware Setup**
Top view
<img width="860" height="363" alt="image" src="https://github.com/user-attachments/assets/559aa005-1b39-4f0f-b63e-b823475a3509" />

Bottom view
<img width="750" height="322" alt="image" src="https://github.com/user-attachments/assets/565ad06a-de5d-4eee-9e0f-30fe6113284f" />

hardware components


pin configuration 
<img width="827" height="343" alt="image" src="https://github.com/user-attachments/assets/a6cac9f4-1a0d-453b-b42b-cf27506e7051" />

