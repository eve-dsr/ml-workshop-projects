# Digit Recognition

Draw a handwritten digit (0–9) on a canvas and a trained CNN predicts it in real time.

## How It Works

1. A Pygame window opens as a drawing board (black background)
2. Draw a digit using your mouse
3. On mouse release, the drawn region is extracted, resized to 28×28, and fed into the CNN (`bestmodel.h5`)
4. The predicted digit label is printed to the console
5. Press `n` to clear the canvas and draw again

## Project Structure

```
Digit Recognition/
├── app.py            # Interactive digit drawing board + prediction
├── train.ipynb       # CNN training notebook (MNIST)
├── bestmodel.h5      # Pre-trained CNN model
└── cv_save_image.py  # Utility to save drawn images via OpenCV
```

## Requirements

```bash
pip install keras tensorflow pygame opencv-python numpy
```

## Usage

```bash
cd "Digit Recognition"
python app.py
```

## Training

Open `train.ipynb` in Jupyter to see the full CNN training pipeline on the MNIST dataset.

## Tech Stack

- **Keras / TensorFlow** — CNN model trained on MNIST
- **Pygame** — interactive drawing canvas
- **OpenCV** — image preprocessing
- **NumPy** — array operations
