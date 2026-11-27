# Driver Drowsiness Detection System with Arduino Alert

<p align="center">
  <strong>A Computer Vision-Based Driver Safety Monitoring System</strong>
  <br>
  Real-time drowsiness detection using facial landmarks, eye movement analysis, and Arduino-based alerts.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/dlib-Facial%20Landmarks-orange" alt="dlib">
  <img src="https://img.shields.io/badge/Arduino-Hardware%20Integration-00979D?logo=arduino&logoColor=white" alt="Arduino">
  <img src="https://img.shields.io/badge/Status-Completed-success" alt="Status">
</p>

---

## Overview

Driver fatigue is a major road safety concern. Prolonged eye closure and abnormal head posture can indicate that a driver is becoming drowsy, increasing the risk of accidents.

This project implements a **real-time driver drowsiness detection system** using computer vision. It analyses facial landmarks captured through a webcam, monitors eye closure and head orientation, and activates audio and hardware alerts when signs of fatigue are detected.

The system combines Python-based computer vision with Arduino hardware to demonstrate an integrated approach to driver safety monitoring.

## Project Demo

<p align="center">
  <img src="https://github.com/user-attachments/assets/7e991a69-329f-4a63-9eed-48d1e244e15b" width="100%" alt="Driver sleeping detection alert">
  <br>
  <em>Sleeping state detected — visual warning displayed by the system.</em>
</p>

## Key Features

| Feature | Description |
|---|---|
| Real-time Face Detection | Detects the driver's face through a webcam |
| Facial Landmark Detection | Tracks 68 facial landmarks |
| Eye Closure Detection | Uses Eye Aspect Ratio (EAR) to monitor eye closure |
| Head Tilt Detection | Analyses facial landmark positions to identify abnormal head posture |
| Drowsiness Classification | Identifies active, drowsy, and sleeping states |
| Audio Warning | Plays an MP3 alert through the computer |
| Arduino Integration | Activates an external buzzer through serial communication |
| Alert Cooldown | Uses a 3-second cooldown to prevent repeated alerts |

---

## Screenshots

The following screenshots demonstrate the system's different detection states.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4583747a-99a0-42d7-aa3f-2ef764027b55" width="100%" alt="Drowsiness detected">
  <br>
  <strong>01 — Drowsiness Detection</strong>
  <br>
  <sub>Displays a warning when drowsiness is detected.</sub>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/c599adcb-17e1-419d-a98d-2a76564c6903" width="100%" alt="Head tilt detected">
  <br>
  <strong>02 — Head Tilt Detection</strong>
  <br>
  <sub>Identifies abnormal head orientation using facial landmarks.</sub>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/cfaf80af-b390-4324-96fb-e0eb4cd37ac5" width="100%" alt="Active driver detection">
  <br>
  <strong>03 — Active State</strong>
  <br>
  <sub>Displays the active state when drowsiness or abnormal head tilt is not detected.</sub>
</p>

---

## Technical Approach

### 1. Facial Landmark Detection

The system uses **dlib's 68-point facial landmark predictor** to identify key facial features, including:

- Jaw
- Eyes
- Eyebrows
- Nose
- Lips

The facial landmarks are visualised using 11 colour-coded facial regions, making it easier to monitor facial movements in real time.

### 2. Eye Aspect Ratio (EAR)

Eye closure is detected using the Eye Aspect Ratio (EAR), which measures the relationship between the horizontal and vertical distances of eye landmarks.

The formula is:

\[
EAR = \frac{\|p_2-p_6\|+\|p_3-p_5\|}{2\|p_1-p_4\|}
\]

**Detection logic:**

- EAR threshold: `0.25`
- When EAR falls below the threshold, the eye is considered closed.
- Consecutive eye closures trigger the drowsiness or sleeping state.

### 3. Head Tilt Detection

Head orientation is monitored using jaw landmarks at points 0 and 16.

The head-tilt slope is calculated as:

\[
Tilt = \left|\frac{y_0-y_{16}}{x_0-x_{16}}\right|
\]

**Detection logic:**

- Head-tilt threshold: `0.5`
- A value above the threshold indicates abnormal head posture.

### 4. Alert Mechanism

When drowsiness is detected, the system activates two warning mechanisms.

**Computer Audio Alert**
- Plays an MP3 warning sound.
- Alerts the driver through the computer's audio output.

**Arduino Buzzer Alert**
- Sends a serial command to the Arduino.
- Activates a 5V active buzzer.
- Keeps the buzzer active for approximately 1.5 seconds.
- Uses serial communication at 9600 baud.

A shared **3-second cooldown** prevents alerts from triggering continuously.

---

## System Workflow

```text
       Webcam Input
            |
            v
     Face Detection
            |
            v
  Facial Landmark Detection
            |
       +----+----+
       |         |
       v         v
   Eye Analysis  Head Tilt
    (EAR)       Analysis
       |         |
       +----+----+
            |
            v
    Drowsiness Analysis
            |
       +----+----+
       |         |
       v         v
   Active State  Drowsy / Sleeping
                     |
                     v
                Alert System
                     |
               +-----+-----+
               |           |
               v           v
          PC Audio     Arduino
                        Buzzer
```

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Computer Vision | OpenCV |
| Facial Landmark Detection | dlib |
| Numerical Processing | NumPy |
| Image Processing Utilities | imutils |
| Audio Alerts | playsound |
| Hardware Integration | Arduino Uno |
| Serial Communication | pyserial |
| Hardware Development | Arduino IDE |

## Hardware Requirements

| Component | Purpose |
|---|---|
| Computer / Laptop | Runs the Python application |
| Webcam | Captures the driver's face |
| Arduino Uno | Controls the external buzzer |
| 5V Active Buzzer | Generates warning sound |
| Jumper Wires | Hardware connections |
| USB Cable | Connects Arduino to the computer |

### Arduino Connections

| Buzzer Terminal | Arduino Connection |
|---|---|
| Positive (+) | Digital Pin 8 |
| Negative (-) | GND |

---

## Installation and Setup

### Prerequisites

- Python 3.x
- Arduino IDE
- Webcam
- Arduino Uno
- Required Python libraries

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <PROJECT_FOLDER>
```

### 2. Install Dependencies

```bash
pip install opencv-python numpy dlib imutils playsound pyserial
```

### 3. Download the Facial Landmark Model

Download the dlib 68-point facial landmark predictor:

`shape_predictor_68_face_landmarks.dat`

Place the downloaded model in the project directory, or update its path in the Python application.

### 4. Configure Arduino

1. Connect the 5V active buzzer to Arduino digital pin 8 and GND.
2. Connect the Arduino Uno to your computer through USB.
3. Open the Arduino sketch in Arduino IDE.
4. Select the correct board and serial port.
5. Upload the Arduino program.

### 5. Configure Serial Communication

Ensure that the Python application uses the correct serial port and baud rate.

```python
baud_rate = 9600
```

Update the serial port according to your system.

### 6. Run the Application

```bash
python main.py
```

Replace `main.py` with the actual entry-point filename if it is different.

---

## Detection Parameters

| Parameter | Value |
|---|---:|
| Eye Aspect Ratio Threshold | 0.25 |
| Head Tilt Threshold | 0.5 |
| Serial Communication Baud Rate | 9600 |
| Buzzer Activation Duration | 1.5 seconds |
| Alert Cooldown | 3 seconds |

## Project Structure

```text
Driver-Drowsiness-Detection/
│
├── screenshots/
│   ├── sleeping-detection.jpg
│   ├── drowsy-detection.jpg
│   ├── head-tilt-detection.jpg
│   └── active-detection.jpg
│
├── shape_predictor_68_face_landmarks.dat
├── main.py
├── arduino_code/
│   └── arduino.ino
├── alert.mp3
├── requirements.txt
└── README.md
```

*The structure above is illustrative. Update it to match the actual repository files.*

---

## Future Improvements

- Integrate deep learning-based fatigue detection.
- Improve detection under different lighting conditions.
- Add yawning detection.
- Improve robustness against false-positive alerts.
- Explore GPS-based emergency notifications.
- Develop a mobile application for remote monitoring.

## Disclaimer

This project is developed for educational and research purposes. It is a prototype and is not a certified automotive safety system. It should not be used as a replacement for responsible driving practices or professional driver-monitoring equipment.

---

## Author

**Kaustubh Jagdish Valanjuwani**

B.Tech — Artificial Intelligence and Data Science

GitHub: [@charlie00769](https://github.com/charlie00769)

---

<p align="center">
  <strong>If you found this project interesting, consider giving it a star!</strong>
  <br>
  Built with Python, Computer Vision, and Arduino.
</p>
