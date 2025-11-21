# Face Recognition System

Computer vision application for face detection and recognition using convolutional neural networks and OpenCV.

## Features
- Real-time face detection using Haar Cascade
- Face recognition using custom CNN architecture
- Webcam-based face registration
- Batch processing support
- Persistent face database

## Requirements
- Python 3.7+
- PyTorch
- OpenCV
- NumPy

## Installation
```bash
pip install torch torchvision opencv-python numpy matplotlib
```

## Usage
```bash
python face_recognition.py
```

## Architecture
- CNN with 3 convolutional layers
- 128-dimensional face embeddings
- Cosine similarity for face matching
- Confidence threshold: 0.60
