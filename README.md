# Task 1: Timed Movement Sequence

## 🔗 Project Link
**Simulation / Workspace:** [https://www.tinkercad.com/things/lebWJArHkP6-quad-dc-motor-system]
<img width="723" height="610" alt="Screenshot 2026-07-23 023217" src="https://github.com/user-attachments/assets/dbb8875f-6e45-4376-a397-6ed890eebbd4" />

## 📌 Project Description
This task simulates a mobile robot driving system that relies on a pre-programmed, time-based control sequence. The robot's directions (forward, backward, turning) are controlled by sending digital signals from the Arduino microcontroller to the motor driver. The duration of each specific movement is managed using standard time delays.

## 🛠️ Hardware Components
* Arduino UNO Microcontroller
* L293D Motor Driver
* 4 DC Motors (paired into two channels: left and right)
* 9V Power Supply (dedicated to the motors to prevent drawing high current from the Arduino)

## ⚙️ How It Works
1. The system initializes the Arduino pins connected to the L293D driver as OUTPUT.
2. The code continuously executes the movement sequence programmed inside the `loop()` function.
3. Movement directions are controlled by toggling the logic states (HIGH/LOW) of each motor's terminals.
4. The duration of each directional movement is determined by the `delay()` function.

## ⚠️ Wiring Notes
* The motor power supply (VCC2 on the L293D) is strictly isolated from the logic power supply (VCC1 5V from the Arduino). This isolation is critical to protect the Arduino board from hardware damage or unexpected power resets.
