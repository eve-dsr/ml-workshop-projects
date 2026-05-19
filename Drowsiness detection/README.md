# Drowsiness Detection

Real-time driver drowsiness detection using a webcam, OpenCV, and a Keras CNN model.

## How It Works

1. Captures live webcam frames
2. Detects the face using a Haar cascade classifier
3. Extracts the left and right eye regions
4. Passes each eye through a trained CNN (`cnnCat2.h5`) that classifies it as **Open** or **Closed**
5. Maintains a running **score** — increments when both eyes are closed, decrements when open
6. When the score exceeds 15, an alarm sounds and a red warning border flashes on screen

## Project Structure

```
Drowsiness detection/
├── drowsiness detection.py   # Main detection script
├── model.py                  # CNN model definition / training script
├── alarm.wav                 # Alarm sound
├── models/
│   └── cnnCat2.h5            # Pre-trained CNN model
└── dataset/
    ├── train/                # Training images (open/closed eyes)
    └── test/                 # Test images
```

## Requirements

```bash
pip install opencv-python keras tensorflow pygame numpy
```

## Usage

```bash
python "drowsiness detection.py"
```

> Press `q` to quit.

**Note:** Update the absolute paths in the script (for `alarm.wav` and `cnnCat2.h5`) to match your local directory before running.

## Tech Stack

- **OpenCV** — face and eye detection via Haar cascades
- **Keras / TensorFlow** — CNN for eye state classification
- **Pygame** — audio alarm
- **NumPy** — image preprocessing
