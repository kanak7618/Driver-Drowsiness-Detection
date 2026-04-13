# Driver Drowsiness Detection System

## Overview
The Driver Drowsiness Detection System is a computer vision-based application that monitors a driver's eye activity in real-time to detect signs of drowsiness. It uses facial landmark detection to compute the Eye Aspect Ratio (EAR) and triggers an alert when prolonged eye closure is detected.

---

## Features
- Real-time face detection using webcam
- Eye landmark detection using dlib
- Eye Aspect Ratio (EAR) calculation
- Drowsiness alert system with sound notification
- Lightweight and efficient implementation

---

## Tech Stack
- Python
- OpenCV
- dlib
- NumPy
- imutils

---

## Project Structure
ai-driver-safety-master/

├── detect_drowsiness.py  
├── shape_predictor_68_face_landmarks.dat  
├── alarm.wav  
├── README.md  

---

## Installation

### 1. Clone the Repository
git clone https://github.com/kanak7618/ai-driver-safety.git  
cd ai-driver-safety  

### 2. Create Virtual Environment
python3 -m venv .venv  
source .venv/bin/activate  

### 3. Install Dependencies
pip install numpy opencv-python imutils dlib playsound==1.2.2  

---

## Usage

Run the following command:
python detect_drowsiness.py  

- The webcam will open and start detecting the face  
- If the eyes remain closed for a certain duration, an alarm will be triggered  

---

## How It Works
1. Detect face using OpenCV  
2. Extract facial landmarks using dlib  
3. Calculate Eye Aspect Ratio (EAR)  
4. Monitor EAR over time  
5. Trigger alert if EAR falls below threshold  

---

## Requirements
- Python 3.10+ (Recommended: 3.10 or 3.11)  
- Webcam  

---

## Future Improvements
- Add head pose detection  
- Improve accuracy using deep learning  
- Mobile application integration  
- Dashboard for monitoring driver state  

---

## Author
Kanak Rajput  

---

## License
This project is open-source and available under the MIT License.
