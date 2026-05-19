# Face Recognition & Criminal Identification System

A full-featured Tkinter GUI application for face-based person identification. Register suspects by capturing face images, train an LBPH recognizer, and identify/log them with timestamps.

## Features

- **Register** a new person — capture 80 face samples via webcam
- **Train** the LBPH face recognizer on captured images (password protected)
- **Identify** — real-time face recognition from webcam with confidence score
- **Log** — saves recognized faces with name, ID, date, and time to a CSV file
- **Live table** — displays today's recognized entries in a Treeview widget
- Password management (change password)

## Project Structure

```
face-recognition-system/
├── main.py                           # Full Tkinter GUI application
└── haarcascade_frontalface_default.xml  # Haar cascade for face detection
```

> On first run, the app creates:
> - `TrainingImage/` — captured face samples
> - `TrainingImageLabel/` — trained LBPH model (`.yml`)
> - `SuspectDetails/` — registered person records (CSV)
> - `Recognised/` — daily recognition logs (CSV)

## Requirements

```bash
pip install opencv-python numpy pandas Pillow
```

## Usage

```bash
cd face-recognition-system
python main.py
```

**Workflow:**
1. Enter ID and Name in the right panel
2. Click **Take Images** — webcam captures 80 face samples
3. Click **Save Criminal Data** (enter password when prompted)
4. Click **Verify & Identify** in the left panel to start recognition

## Tech Stack

- **OpenCV** — LBPH face recognizer + Haar cascade detection
- **Tkinter / ttk** — GUI with Treeview table
- **pandas** — CSV-based record management
- **Pillow** — image loading for training
- **NumPy** — array operations
