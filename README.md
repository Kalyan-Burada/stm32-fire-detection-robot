# STM32 Fire Detection and Obstacle Avoidance Robot 🔥🤖

An autonomous robot built using the **STM32F4 microcontroller** that detects fire using a flame sensor and avoids obstacles using an IR sensor.  
The system is implemented using **bare-metal Embedded C** with **direct register-level programming**, without using Arduino or HAL libraries.

---

## 📌 Project Overview

Fire accidents in hazardous and industrial environments require fast and reliable detection systems.  
This project demonstrates a **real-time embedded robotic system** capable of:

- Detecting fire using a flame sensor
- Identifying obstacles using an IR sensor
- Making autonomous movement decisions
- Indicating fire detection using an onboard LED

The robot continuously monitors sensor data and reacts accordingly, making it suitable for **fire monitoring and safety applications**.

---

## 🎯 Objectives

- Implement flame detection using ADC on STM32
- Perform obstacle detection using IR sensing
- Control DC motors for autonomous navigation
- Use onboard LED for fire indication
- Practice bare-metal embedded programming on STM32

---

## 🛠️ Hardware Components

- STM32F4 microcontroller board
- Flame sensor (analog output)
- IR obstacle sensor (analog output)
- Dual motor driver (e.g., L298N)
- DC motors with wheels
- Robot chassis
- Power supply
- Onboard LED (PC13)

---

## 🔌 Pin Configuration

| Function | STM32 Pin |
|--------|-----------|
| Left Motor Forward | PB0 |
| Left Motor Backward | PB1 |
| Right Motor Forward | PB2 |
| Right Motor Backward | PB3 |
| Flame Sensor (ADC) | PA0 |
| IR Sensor (ADC) | PA1 |
| Status LED | PC13 |

> Note: LED on PC13 is **active-low** (LOW = ON).

---

## 🧠 Working Principle

1. The STM32 reads analog values from:
   - Flame sensor via ADC channel PA0
   - IR sensor via ADC channel PA1
2. Flame sensor value is inverted:
flameResult = 4095 - flameValue

3. Based on sensor values, the robot decides whether to:
- Move forward
- Stop
- Turn left to avoid obstacles
4. When fire is detected, the robot stops and turns ON the LED.

---

## 🔁 Decision Logic

| Condition | Action |
|--------|--------|
| Fire detected & path clear | Stop + LED ON |
| No fire & no obstacle | Move forward |
| No fire & obstacle detected | Stop → Turn left |
| Fire detected & obstacle detected | Stop + LED ON |
| Default | Stop |

---

## ⚙️ Software Details

- Language: **Embedded C**
- Programming style: **Bare-metal (register-level)**
- No HAL / Arduino libraries used
- ADC resolution: 12-bit (0–4095)
- Delay implemented using **SysTick timer**
- Clock assumption: **16 MHz**

---

## 📂 Project Structure

stm32-fire-detection-robot/
├── Src/
│ └── main.c # Complete firmware code
├── README.md
└── project files (IDE specific)


---

## 🚀 Build & Run Instructions

1. Create a new STM32 project using:
   - STM32CubeIDE / Keil / ARM GCC
2. Select STM32F4 target device
3. Replace `main.c` with the provided source code
4. Build and flash the firmware using ST-Link
5. Power the robot and observe autonomous behavior

---

## 🧪 Notes

- Flame and IR threshold values may vary based on sensor quality
- Adjust threshold constants for real-world calibration
- External motor driver is required to protect STM32 pins
- Use regulated power supply for stable operation

---

## 🌍 Applications

- Fire monitoring in industrial environments
- Autonomous safety robots
- Embedded systems and robotics education
- Disaster response prototypes

---

## 📜 License

This project is intended for **educational and academic use**.