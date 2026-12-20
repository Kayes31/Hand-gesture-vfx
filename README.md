# Hand-gesture-vfx

Real-time webcam hand-gesture VFX application built with Python, OpenCV, MediaPipe, and NumPy. It tracks your hands in real time and renders neon hand skeletons, pulsing auras, fingertip beams, join bursts, and a rotating magic shield.

## Features

- Real-time hand tracking with glowing neon skeletons
- Pulsing hand auras
- Rotating magic shield on an open palm
- Fingertip energy beams and burst effects when hands get close
- Live toggleable VFX controls via keyboard

## Requirements

- Windows / macOS / Linux
- Python 3.11 (recommended)
- Webcam
- Dependencies: `opencv-python`, `numpy`, `mediapipe==0.10.21`

> **Note on MediaPipe:** This script uses `mp.solutions.hands`, which was removed in newer MediaPipe releases (1.x). Make sure to install `mediapipe==0.10.21` (or `0.10.18` if `0.10.21` isn't available for your environment).

## Installation & Setup (Windows PowerShell)

1. **Clone or download this repository**
   ```powershell
   git clone [https://github.com/Kayes31/Hand-gesture-vfx.git](https://github.com/Kayes31/Hand-gesture-vfx.git)
   cd Hand-gesture-vfx
