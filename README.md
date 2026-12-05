# ADRUINO-CAR-PID-SYSTEM
# Arduino Car PID System

A closed-loop **PID (Proportional–Integral–Derivative)** distance-control robot car built with **Arduino Uno**, **L298N H-bridge motor driver**, **HC-SR04 ultrasonic sensor**, and an **SG90 servo motor**. Instead of stopping abruptly or moving at a fixed speed, the car smoothly regulates its PWM speed and direction to maintain a target distance of **20 cm** from an obstacle.

---

## Key Features
- **Manual PID Implementation:** Built from scratch without external PID libraries (`Error = Actual Distance - Setpoint`).
- **Smooth Motion & Deadzone Compensation:** Uses hardware PWM (`ENA`, `ENB`), a minimum effective torque floor (`MIN_PWM = 140`), and gradual ramping (`PWM_STEP = 30`) to prevent stalling and sudden jerks.
- **Anti-Windup & Derivative Guard:** Implements conditional integral anti-windup, resets the integral term inside the `±1 cm` deadband, and eliminates startup derivative kick via a `firstReading` flag.
- **Sensor Fault Handling:** Safely stops the motors if ultrasonic readings time out or fall outside `[2 cm, 250 cm]`.
- **Real-Time Telemetry:** Outputs `Setpoint`, `Distance`, `Error`, and `Output` formatted for both the Arduino Serial Monitor and Serial Plotter (`9600 baud`).
- **MATLAB PID Validation (Bonus):** Includes transfer function estimation (`G(s) = 0.25 / (0.4s² + s)`), `pidTuner` simulation, and hardware-vs-simulation comparison.

---

## Hardware Components
- Arduino Uno
- L298N Dual H-Bridge Motor Driver
- 4× DC Geared TT Motors
- HC-SR04 Ultrasonic Sensor
- SG90 Micro Servo Motor (locked at `90°` forward)
- E-TEN1321 Toggle Switch (master power)
- 7.4V–12V Battery Pack, Breadboard & Jumper Wires

---

## Pin Connections

| Component | Module Pin | Arduino Uno Pin | Notes |
| :--- | :--- | :--- | :--- |
| **HC-SR04** | `Trig` / `Echo` | `D3` / `D2` | Powered via `+5V` & `GND` rail |
| **L298N Enable** | `ENA` / `ENB` | `D11` / `D6` | Hardware PWM (jumpers removed) |
| **L298N Direction** | `IN1`, `IN2`, `IN3`, `IN4` | `D10`, `D9`, `D8`, `D7` | Motor direction control |
| **L298N Motors** | `OUT1(−)/OUT2(+)`, `OUT3(−)/OUT4(+)` | Right / Left Motors | Parallel per side |
| **SG90 Servo** | `Signal` | `D5` | Locked at `90°` facing forward |

---

## Final PID & Control Parameters

| Parameter | Value | Description |
| :--- | :--- | :--- |
| **Setpoint** | `20.0 cm` | Target distance from obstacle |
| **Deadband (Tolerance)** | `±1.0 cm` | Motors stop within `19–21 cm` |
| **Sampling Time (`Ts`)** | `100 ms` | Fixed 10 Hz control loop |
| **`Kp` / `Ki` / `Kd`** | `6.0` / `0.2` / `2.0` | Empirically tuned hardware gains |
| **`MIN_PWM` / `PWM_STEP`** | `140` / `30` | Friction compensation & smooth ramp |

---

## MATLAB Bonus Summary
- **Estimated Plant Model:** `G(s) = 0.25 / (s · (0.4s + 1))`
- **MATLAB `pidTuner` Gains:** `Kp = 21.09`, `Ki = 13.47`, `Kd = 7.337` (Response Time `0.4492 s`)
- **Hardware Gains Simulated in MATLAB (`6.0, 0.2, 2.0`):** `2.06%` overshoot, `0%` undershoot, `4.462 s` peak time.
- **Hardware vs. Simulation Gap:** Physical static friction (`MIN_PWM = 140`), `255 PWM` actuator saturation, `100 ms` discrete sampling, and ultrasonic noise require lower, more conservative gains on the real car than the ideal linear MATLAB model suggests.

---

## Repository Contents
- `Car_PID_System.ino` — Final commented Arduino PID source code
- `Car_PID_System_Report.pdf` — Circuit diagram, closed-loop block diagram, code flowchart & tuning explanation
- `Car_PID_MATLAB_Bonus_Report.pdf` — MATLAB modeling, `pidTuner` screenshots & comparison report

---

## How to Run
1. Wire the components according to the pin table above (ensure a **common GND** between battery, L298N, Arduino, and sensors).
2. Remove the `ENA` and `ENB` jumpers on
