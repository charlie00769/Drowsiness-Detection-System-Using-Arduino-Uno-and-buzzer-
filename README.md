# Driver Drowsiness Detection System with Arduino Alert

A real-time driver drowsiness detection system built using Python, OpenCV, and Arduino. The system monitors a driver's eye movements and head posture through a webcam to identify signs of fatigue and trigger audio and hardware alerts.

## Project Overview

Driver fatigue is a major cause of road accidents. This project uses computer vision to monitor facial landmarks, detect prolonged eye closure and abnormal head tilt, and generate alerts when drowsiness is identified.

The system combines:
- **Computer Vision:** Facial landmark detection using OpenCV and dlib.
- **Drowsiness Detection:** Eye Aspect Ratio (EAR) and head-tilt analysis.
- **Audio Alert:** A warning sound played through the computer.
- **Hardware Alert:** An Arduino-controlled buzzer activated when drowsiness is detected.

## Features

- Real-time face and facial landmark detection.
- Detection using 68 facial landmarks.
- 11 colour-coded facial regions for visual monitoring.
- Eye closure detection using Eye Aspect Ratio (EAR).
- Head posture monitoring using facial landmark coordinates.
- Drowsiness and sleeping-state detection.
- PC-based audio warning.
- Arduino-based buzzer alert.
- Shared 3-second alert cooldown to avoid repeated warnings.

## Screenshots

### 1. Sleeping Detection

The system identifies prolonged eye closure and displays a sleeping alert.

![Sleeping Detection](screenshots/sleeping-detection.jpg)

### 2. Drowsiness Detection

The system detects signs of drowsiness and displays a warning on the webcam feed.

![Drowsiness Detection](screenshots/drowsy-detection.jpg)

### 3. Head Tilt Detection

The system monitors facial landmarks to identify abnormal head posture.

![Head Tilt Detection](screenshots/head-tilt-detection.jpg)

### 4. Active State

The system displays the active state when drowsiness or abnormal head tilt is not detected.

![Active State](screenshots/active-detection.jpg)

## How It Works

The system continuously captures frames from a webcam and analyses facial landmarks to identify signs of driver fatigue.

### 1. Facial Landmark Detection

The system uses dlib's 68-point facial landmark predictor to identify important facial features, including the eyes, jaw, nose, and lips.

These landmarks are divided into 11 colour-coded regions for visualisation and monitoring.

### 2. Eye Aspect Ratio (EAR)

Eye closure is detected using the Eye Aspect Ratio (EAR).

The EAR is calculated using six facial landmark points around each eye:

\[
EAR = \frac{\|p_2-p_6\|+\|p_3-p_5\|}{2\|p_1-p_4\|}
\]

Where:
- \(p_1\) and \(p_4\) represent horizontal eye corners.
- \(p_2,p_3,p_5,p_6\) represent vertical eye landmarks.

**Detection logic:**
- EAR threshold: `0.25`
- When EAR falls below the threshold, the eye is considered closed.
- Consecutive eye closures trigger the drowsiness or sleeping state.

### 3. Head Tilt Detection

Head posture is monitored using the jaw landmarks at points 0 and 16.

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
- Arduino activates a 5V active buzzer.
- Buzzer remains active for approximately 1.5 seconds.
- Serial communication operates at 9600 baud.

A shared 3-second cooldown prevents repeated alerts from triggering continuously.

## Hardware Requirements

| Component | Description |
|---|---|
| Webcam | Captures the driver's face |
| Arduino Uno | Controls the buzzer |
| 5V Active Buzzer | Generates warning sound |
| Jumper Wires | Hardware connections |
| Computer | Runs the Python application |

### Arduino Connections

| Buzzer Pin | Arduino Pin |
|---|---|
| Positive (+) | Digital Pin 8 |
| Negative (-) | GND |

## Software Requirements

- Python 3.x
- OpenCV 4.x
- NumPy
- dlib
- imutils
- playsound
- pyserial
- Arduino IDE

## Installation and Setup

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

Place the model file in the project directory, or update the model path in your Python code.

### 4. Connect Arduino

- Connect the active buzzer's positive terminal to Arduino digital pin 8.
- Connect the negative terminal to GND.
- Connect Arduino to your computer using USB.
- Upload the corresponding Arduino sketch.
- Check the correct serial port used by your Arduino.

### 5. Configure Serial Communication

Ensure that the Python application uses the correct Arduino serial port and baud rate:

```python
baud_rate = 9600
```

Update the port according to your system.

### 6. Run the Application

```bash
python main.py
```

Replace `main.py` with the actual entry-point filename if it is different.

## Detection Parameters

| Parameter | Threshold / Value |
|---|---|
| Eye Aspect Ratio (EAR) | 0.25 |
| Head Tilt Slope | 0.5 |
| Arduino Baud Rate | 9600 |
| Buzzer Activation Duration | 1.5 seconds |
| Alert Cooldown | 3 seconds |

## Project Structure

```text
Driver-Drowsiness-Detection/
│
├── screenshots/
│   ├── sleeping-detection.jpg
<img width="691" height="1536" alt="ChatGPT Image Nov 27, 2026, 01_54_07 PM" src="https://github.com/user-attachments/assets/7e991a69-329f-4a63-9eed-48d1e244e15b" />
<img width="1536" height="1241" alt="ChatGPT Image Nov 27, 2026, 01_54_16 PM" src="https://github.com/user-attachments/assets/4583747a-99a0-42d7-aa3f-2ef764027b55" />
<img width="1536" height="1203" alt="ChatGPT Image Nov 27, 2026, 01_54_24 PM" src="https://github.com/user-attachments/assets/c599adcb-17e1-419d-a98d-2a76564c6903" />
<img width="1536" height="1218" alt="ChatGPT Image Nov 27, 2026, 01_54_35 PM" src="https://github.com/user-attachments/assets/cfaf80af-b390-4324-96fb-e0eb4cd37ac5" />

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

*Update the structure to match the actual files and folders in your repository.*

## Future Improvements

- Integrate advanced deep learning models for fatigue detection.
- Improve detection under different lighting conditions.
- Add yawning detection.
- Implement GPS-based emergency notifications.
- Develop a mobile application for remote monitoring.
- Improve robustness against false-positive alerts.

## Disclaimer

This project is developed for educational and research purposes. It is a prototype and should not be considered a certified automotive safety system or a replacement for responsible driving practices.

## Author

**Kaustubh Jagdish Valanjuwani**

GitHub: [@charlie00769](https://github.com/charlie00769)

---

If you find this project useful, consider giving the repository a star!
