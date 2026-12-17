# AuraLink – NaviShield (Software-only simulation)

This is a browser-based demonstration of the proposed AuraLink concept. It does not require ESP32 boards, sensors, UWB modules, or any other physical equipment.

## Requirements
- Python 3.9 or newer
- Internet connection only if Flask is not already installed (pip downloads it)

## Run on Windows
1. Extract the ZIP file.
2. Open Command Prompt in the extracted `auralink_software` folder.
3. Install dependencies:
   `py -m pip install -r requirements.txt`
4. Start the application:
   `py app.py`
5. Open `http://127.0.0.1:5000` in Chrome, Firefox, or Edge.

## Run on macOS / Linux
```bash
python3 -m pip install -r requirements.txt
python3 app.py
```
Then open `http://127.0.0.1:5000`.

## Features
- 2D road scenario with a simulated vehicle, pedestrians, and an obstacle.
- Geometric line-of-sight occlusion check.
- Distance estimate in screen pixels.
- Illustrative time-to-collision (TTC) indicator.
- Visual warning states and event log.
- Controls to pause, reset, add pedestrians, move the obstacle, and adjust simulated speed.

## Important limitations
All positions, motion, distances, and alerts are simulated in software. Distance is shown in canvas pixels, not calibrated metres. TTC uses a simplified illustrative closing-speed estimate. The project does not detect actual people or vehicles through a camera, does not communicate with road users, and must not be represented as a tested safety device. Real-world deployment would require sensing hardware, calibration, validation, and safety engineering.
