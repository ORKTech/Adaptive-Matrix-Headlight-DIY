# Adaptive-Matrix-Headlight-DIY
Adaptive 7-zone LED matrix headlight system using ATMega328P and IR sensors

## This system:

> Detects objects using IR sensors
> Dynamically disables LEDs in that zone
> Dims neighboring LEDs
> Maintains maximum illumination elsewhere


## ⚙️ Features
✅ 7-zone adaptive beam control
✅ Multi-object detection
✅ Smooth brightness transitions
✅ Sensor auto-calibration
✅ Boot animation
✅ SoftPWM for full pin usage

## 🧠 How It Works
Sensor → Detection → Zone Mapping → Brightness Control → PWM Output
Object detected → center LED OFF
Adjacent LEDs → DIM
Others → FULL brightness
🔌 Hardware
Arduino Nano
7 IR sensors
7 LEDs (or LED strip segments)
Resistors
Power supply

## 🖼️ Wiring Diagram

## 🎥 Demo

(Add GIF or YouTube link)

## 🚀 Future Improvements
 Replace SoftPWM with hardware PWM driver (PCA9685)
 Increase zones (7 → 16+)
 Add camera-based detection (OpenCV)
 CAN integration (real car simulation)
