Face Recognition & Face Locking System
5-Point Facial Landmark Pipeline (Windows)
Overview

This project implements a real-time face recognition and face locking system using a 5-point facial landmark pipeline, face alignment, and ArcFace embeddings.
It is optimized for Windows and designed to run cleanly on Python 3.12 using CPU-only ONNX inference.

The system is modular, lightweight, and suitable for academic projects, research, and practical security applications.

Features

Real-time multi-face detection

Face recognition using ArcFace embeddings

Face locking onto a selected identity

Facial action detection:

Head movement

Eye blinking

Smiling

Automatic history logging per identity

Windows-optimized pipeline

Project Structure
Face_recognition/
│
├── .venv/
├── buffalo_l/
├── data/
│   ├── enroll/
│   └── db/
│
├── models/
│   └── embedder_arcface.onnx
│
├── src/
│   ├── __init__.py
│   ├── detect.py
│   ├── recognize.py
│   ├── haar_5pt.py
│   ├── align.py
│   ├── embed.py
│   ├── enroll.py
│   ├── evaluate.py
│   ├── face_lock.py
│   ├── action_detection.py
│   ├── history_logger.py
│   └── camera.py
│
├── init_project.py
└── README.md

Python Version
Python 3.12.4

Setup (Windows)
Create Virtual Environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

Install Dependencies
pip install --upgrade pip
pip install opencv-python numpy onnxruntime mediapipe insightface

MediaPipe Fix (Required)
pip uninstall mediapipe -y
pip install mediapipe==0.10.9

ArcFace Model Setup
Copy-Item buffalo_l\w600k_r50.onnx models\embedder_arcface.onnx

Run the System

Always run as a module:

python -m src.detect


This starts:

Webcam capture

Face detection & recognition

Face locking

Action tracking and logging

Face Locking & Logs

Locks onto a recognized identity

Tracks movement, blink, and smile

Saves logs to:

history/<identity>_history_YYYYMMDDHHMMSS.txt

Common Errors
ModuleNotFoundError

Ensure src/__init__.py exists

Run using:

python -m src.detect

MediaPipe Errors
pip install mediapipe==0.10.9

Technical Notes

Uses 5-point facial landmarks

CPU-only ONNX inference

Optimized for Windows environments

Future Work

FAISS-based face search

Graphical user interface (GUI)

Multi-face locking

Database-based logging

License

This project is intended for educational and research purposes.