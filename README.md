# Quadruped Spider Robot 🤖🕷️

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/platform-Arduino%20Uno-blue)](https://www.arduino.cc/)
[![Servos](https://img.shields.io/badge/servos-12%20DOF-green)]()

A 12-DOF quadruped robot platform with inverse kinematics-based locomotion. This robot can stand, walk forward/backward, and turn left/right using a trot gait pattern.

## 📋 Features

- 🦿 **12 Degrees of Freedom** (3 servos per leg × 4 legs)
- 🚶 **Trot Gait Walking** - Opposite legs move together for stability
- 🔄 **Turning Capability** - Left and right turns with adjustable angles
- 📈 **Smooth Motion** - Gradual acceleration/deceleration for natural movement
- 🔧 **Inverse Kinematics** - Cartesian coordinate control for intuitive programming
- 📡 **Serial Debugging** - Real-time status updates via Serial Monitor

## 🎥 Demo

[Add link to video of your robot in action]

## 🛠️ Hardware Requirements

### Components
- 1 × Arduino Uno (or compatible)
- 12 × Servo motors (SG90 or MG995 recommended)
- 1 × External power supply (5V-6V, 5A minimum)
- 1 × Robot chassis (3D printed or laser cut)
- 1 × Battery pack (for wireless operation)
- Jumper wires and breadboard

### Pin Configuration
|  Leg  |   Position  | Servo 1 | Servo 2 | Servo 3 |
|-------|-------------|---------|---------|---------|
| Leg 0 | Front Right | Pin 3   | Pin 4   | Pin 2   |
| Leg 1 | Front Left  | Pin 6   | Pin 7   | Pin 5   |
| Leg 2 | Back Right  | Pin 9   | Pin 8   | Pin 10  |
| Leg 3 | Back Left   | Pin 12  | Pin 11  | Pin 13  |

## 📥 Installation

### 1. Install Arduino IDE
Download and install from [arduino.cc](https://www.arduino.cc/en/software)

### 2. Install Required Libraries
```bash
# Open Arduino IDE
# Go to Sketch → Include Library → Manage Libraries
# Install:
- Servo (built-in)
- FlexiTimer2 (by Javier Valencia)
