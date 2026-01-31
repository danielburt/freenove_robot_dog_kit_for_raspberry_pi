# CLAUDE.md

## Project Overview

Freenove Robot Dog Kit for Raspberry Pi — a quadruped robot controlled via TCP/IP client-server architecture. The Raspberry Pi runs the server (hardware control), and a desktop app (Windows/Mac) acts as the client (user interface). Written entirely in Python 3.

## Repository Structure

```
Code/
├── Server/          # Runs on Raspberry Pi — hardware control, video streaming, command processing
├── Client/          # Desktop GUI — sends commands, receives video, vision tracking
├── Libs/            # Bundled libraries (rpi-ws281x for LEDs, mpu6050 for IMU)
├── Patch/           # OS-level config patches (SPI, Bullseye fixes)
└── setup.py         # Installation script (installs libs + system deps)
Application/         # Precompiled client executables (Windows, macOS)
Datasheet/           # Hardware datasheets (ADS7830 ADC, PCA9685 PWM driver)
Picture/             # UI assets
Tutorial.pdf         # Assembly and usage guide
```

## Key Server Files (`Code/Server/`)

| File | Purpose |
|------|---------|
| `main.py` | Entry point. PyQt5 GUI or headless mode (`-n -t` flags) |
| `Server.py` | TCP server on port 5001 (commands) and 8001 (video streaming) |
| `Control.py` | Core motion: inverse kinematics, gait logic, command dispatch loop |
| `Action.py` | Choreographed movements (push-ups, wave, etc.) |
| `Servo.py` | PCA9685 PWM servo control (12 servos, 3 per leg) |
| `IMU.py` | MPU6050 accelerometer/gyroscope with Kalman filtering |
| `Led.py` | WS2812B/SK6812 LED strip control |
| `Ultrasonic.py` | HC-SR04 distance sensor |
| `ADS7830.py` | Battery voltage ADC |
| `PID.py` | PID control loop |
| `Kalman.py` | Kalman filter |
| `Command.py` | Command protocol constants |
| `parameter.py` | PCB version (V1.0/V2.0) and Pi version (3/4/5) detection |

## Key Client Files (`Code/Client/`)

| File | Purpose |
|------|---------|
| `Main.py` | Desktop GUI, keyboard/mouse input, UI management |
| `Client.py` | TCP socket communication, video reception, ball/face detection |
| `Calibration.py` | Servo calibration interface |
| `Face.py` | Face detection/recognition with OpenCV |
| `IP.txt` | Server IP address config |

## Running the Project

**Install (on Raspberry Pi):**
```bash
cd Code && sudo python setup.py
```

**Start server:**
```bash
cd Code/Server
python main.py          # With GUI
python main.py -n -t    # Headless (no UI, start TCP)
```

**Start client:**
```bash
cd Code/Client
python Main.py
```
Edit `Code/Client/IP.txt` with the Pi's IP address first.

## Communication Protocol

Commands are pipe/hash-delimited strings over TCP:
```
CMD_MOVE_FORWARD#8
CMD_HEIGHT#20
CMD_LED#MOD#R#G#B
CMD_HEAD#90
```
Responses: `CMD_POWER#7.2`, `CMD_SONIC#45`

Port 5001 = commands, Port 8001 = JPEG video stream.

## Hardware Configuration

- **12 servos** via PCA9685 (I2C 0x40) — 3 DOF per leg × 4 legs
- **MPU6050 IMU** (I2C 0x68) — orientation/balance
- **ADS7830 ADC** (I2C 0x48) — battery voltage
- **LEDs**: GPIO18/PWM (PCB V1.0) or SPI/GPIO10 (PCB V2.0)
- **Ultrasonic**: GPIO 27 (trigger), 22 (echo)
- **Buzzer**: GPIO 17
- **Calibration data**: `Code/Server/point.txt`
- **Hardware params**: `Code/Server/params.json` (auto-generated)

## Code Conventions

- **Python 3**, UTF-8 encoding headers (`# -*- coding: utf-8 -*-`)
- **Naming**: snake_case for functions/variables, CamelCase for classes
- **UI**: PyQt5 with generated `ui_*.py` files
- **Threading**: `threading.Thread` for concurrent operations
- **Error handling**: Broad try-except with print (hardware fault tolerance)
- **Hardware abstraction**: One class per hardware component
- **Motion control**: Inverse kinematics in `Control.coordinateToAngle()` / `angleToCoordinate()`
- **Sensor fusion**: Quaternion orientation + Kalman filter in `IMU.py`

## Dependencies

PyQt5, picamera2, numpy, opencv-python (cv2), smbus2, gpiozero, spidev, Pillow, mpu6050-raspberrypi, rpi_ws281x

## Important Notes

- PCB V1.0 supports Pi 3/4 only; PCB V2.0 supports Pi 3/4/5
- Auto-rest after 600 seconds continuous operation
- Low battery shutdown at 6.4V
- Leg position range: 25–130mm
- Video stream resolution: ~400×300 JPEG
- License: Creative Commons (see LICENSE.txt)
