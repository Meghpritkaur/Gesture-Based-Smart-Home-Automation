# Gesture Controlled Smart Home Automation

## Project Description

Gesture Controlled Smart Home Automation is an IoT-based project that enables users to control home appliances using hand gestures. The system uses a laptop camera to detect hand gestures with MediaPipe and OpenCV. The detected gesture is sent to an ESP32 microcontroller, which performs the corresponding action such as turning an LED on/off or controlling fan speed.

---

## Objectives

- Develop a touch-free home automation system.
- Implement real-time hand gesture recognition.
- Integrate computer vision with IoT devices.
- Improve convenience and accessibility through gesture-based control.

---

## Features

- Real-time hand gesture detection
- LED ON/OFF control
- Fan speed control
- Serial communication with ESP32
- User-friendly and touchless operation

---

## Technologies Used

- Python
- OpenCV
- MediaPipe
- ESP32
- PlatformIO
- Arduino Framework

---

## Hardware Components

- ESP32 Development Board
- LED
- DC Fan
- Breadboard
- Jumper Wires
- USB Cable

---

## Project Workflow

1. Capture hand gestures using the laptop camera.
2. Detect and classify gestures with MediaPipe.
3. Send gesture commands from Python to ESP32.
4. ESP32 processes the command.
5. Control connected appliances based on the received command.

---

## How it works

The webcam captures live video input

Hand is detected using MediaPipe

Finger counting logic is applied

Based on gesture:

1 Finger → LED ON

0 Finger → LED OFF

2 Fingers → Fan ON

3 Fingers → Fan OFF

The system performs actions in real time

---

## How to run this project

Step 1: Install Dependencies

      pip install opencv-python mediapipe

      
Step 2: Run the Python File

      python main.py

---

## Folder Structure

```
📦 gesture-home-automation
 ┣ 📜 main.py
 ┣ 📁 images
 ┣ 📜 README.md
```

---

## Demo video

posted on our linkedin profile


## Future Enhancements

- Voice-controlled automation
- Mobile application integration
- Wi-Fi-based appliance control
- Support for multiple home appliances
- Cloud monitoring and control

---

## Developed by 
Dhami Meghprit kaur
&
Priyanka Gounder

## Support
If you like this project, please ⭐ star the repository!
