# ML Workshop Projects

A collection of machine learning and computer vision projects built during an ML workshop. These projects cover real-time computer vision, NLP, classical ML algorithms, and deep learning.

## Projects

### 1. [Drowsiness Detection](./Drowsiness%20detection/)
Real-time driver drowsiness detection using a webcam. Detects eye state (open/closed) via a CNN model and sounds an alarm when the driver appears sleepy.
**Tech:** OpenCV, Keras, CNN, Haar Cascades, Pygame

### 2. [Digit Recognition](./Digit%20Recognition/)
Draw a digit (0–9) on a canvas and a trained CNN predicts it in real time. Includes the training notebook and the interactive Pygame drawing board.
**Tech:** Keras, CNN, Pygame, OpenCV, MNIST

### 3. [Mental Health Detection](./mental-health-detection/)
Detects stress/mental health disorders from tweets using NLP and five ML algorithms (SVM, Random Forest, KNN, K-Means, Decision Tree). Includes an accuracy comparison graph.
**Tech:** scikit-learn, NLP, Keras, Tkinter, pandas

### 4. [Face Recognition & Criminal Identification](./face-recognition-system/)
A full Tkinter GUI system that captures face images, trains an LBPH face recognizer, and identifies/logs suspects with timestamps.
**Tech:** OpenCV (LBPH), Tkinter, pandas, CSV

### 5. [Simple Linear Regression](./Simple-Linear-Regression-K9/)
A well-documented Jupyter notebook modelling the relationship between Sales and Advertising data. Covers OLS, RMSE, R² score, and underfitting analysis.
**Tech:** scikit-learn, pandas, matplotlib, NumPy

### 6. [Face Recognizer](./detect.py)
Standalone real-time face recognition script using LBPH and a Haar cascade classifier.
**Tech:** OpenCV, NumPy

### 7. [Login System](./test.py)
A Tkinter-based login/register GUI backed by SQLite.
**Tech:** Tkinter, SQLite3

## Tech Stack

![Python](https://img.shields.io/badge/Python-3.x-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-red)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)
![Tkinter](https://img.shields.io/badge/Tkinter-GUI-lightgrey)

## Setup

```bash
pip install opencv-python keras tensorflow pygame scikit-learn pandas nltk matplotlib Pillow
```

For the drowsiness detection project, also run:
```bash
python -m nltk.downloader stopwords
```
