# AI-Powered Face and Emotion Analysis System

<p align="center">
  <strong>A desktop application for analyzing video files, detecting faces, and displaying real-time emotion estimates.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white" alt="Python 3.11">
  <img src="https://img.shields.io/badge/GUI-Tkinter-4B8BBE" alt="Tkinter">
  <img src="https://img.shields.io/badge/AI-YOLOv8-00FFFF" alt="YOLOv8">
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Status-Prototype-orange" alt="Prototype">
</p>

---

## Overview

**AI-Powered Face Emotion Analysis System** is a Windows desktop prototype that processes local video files. It uses a YOLOv8 model to detect faces and presents detection boxes, processing status, frame rate, and approximate emotion estimates through a graphical interface.

> [!IMPORTANT]
> The emotion estimates in this project are not scientifically validated classifications. They are calculated from simplified visual characteristics such as brightness, contrast, and texture. They do not represent psychological or medical diagnoses and must not be used to make consequential decisions about individuals.

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Requirements](#requirements)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [Usage](#usage)
- [Generated Files](#generated-files)
- [Project Structure](#project-structure)
- [System Limitations](#system-limitations)
- [Troubleshooting](#troubleshooting)
- [Web Interface Note](#web-interface-note)

## Features

- Load video files from the local device.
- Detect faces with `yolov8n-face.pt`.
- Display up to the three largest faces in each frame.
- Show detection boxes, confidence scores, and emotion estimates directly on the video.
- Measure processing speed and display video progress.
- Automatically select CUDA GPU acceleration when available, with CPU fallback.
- Save a processed copy of the video containing detection overlays.
- Use a dark-themed desktop interface designed for Windows.
- Process video locally without sending it to an external service.

## How It Works

1. The user selects a video file.
2. OpenCV reads the video frame by frame.
3. Each frame is passed to the YOLOv8 face detection model.
4. The three largest detected faces are selected based on bounding-box area.
5. Simple visual features are extracted from each face region, including brightness, variance, and texture.
6. The extracted values are converted into an approximate emotion estimate from:
   - `happy`
   - `sad`
   - `angry`
   - `surprise`
   - `fear`
   - `disgust`
   - `neutral`
7. Results are displayed on the video together with performance statistics, and the processed frames can be saved.

## Requirements

### Minimum

- Windows 10 or later.
- Python 3.11.
- Enough free disk space to save the processed video.
- `yolov8n-face.pt` in the project root.

### Core Packages

- `numpy`
- `opencv-python`
- `Pillow`
- `ultralytics`
- `torch`
- `psutil`

`ultralytics` provides the runtime required for YOLOv8. For faster processing on an NVIDIA GPU, install a PyTorch build compatible with your CUDA version.

## Installation

Create a clean virtual environment instead of using an existing Python environment or the bundled `venv` directory.

### 1. Open PowerShell in the project directory

```powershell
cd "C:\path\to\project"
```

### 2. Create a virtual environment

```powershell
py -3.11 -m venv .venv
```

### 3. Activate the environment

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks script execution, use:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### 4. Upgrade pip and install the core dependencies

```powershell
python -m pip install --upgrade pip
python -m pip install "numpy<2" opencv-python Pillow ultralytics torch psutil
```

> [!NOTE]
> The repository's `requirements.txt` includes additional dependencies for experimental components, and some entries are duplicated or pinned to specific versions. The core packages above are sufficient to run the primary `app.py` interface.

## Running the Application

From the project directory, with the virtual environment activated:

```powershell
python .\app.py
```

Before the first run, verify that `yolov8n-face.pt` is located in the same directory as `app.py`. The application does not require account registration or an external service to process video.

## Usage

1. Click **Load** and select a video file.
2. The file picker supports:
   - MP4
   - AVI
   - MOV
   - MKV
   - WMV
   - FLV
3. Click **Start** to begin analysis.
4. Monitor the current frame, detection boxes, emotion estimate, FPS, and face count.
5. Click **Stop** to halt analysis at any time.
6. Click **Save** during processing to begin recording a processed copy, then click it again to stop saving.

## Generated Files

When saving is enabled, the application creates a new file in the current working directory:

```text
output_<timestamp>.mp4
```

Example:

```text
output_1777075408.mp4
```

The output contains the processed frames recorded during the active saving period.

## Project Structure

```text
.
├── app.py                  # Desktop application entry point
├── config.py               # Experimental Flask configuration
├── requirements.txt        # Extended dependency list
├── yolov8n-face.pt         # Face detection model
├── yolov8n.pt              # Additional YOLO model
├── database/
│   ├── db.py               # Database setup
│   └── models.py           # Analysis data models
├── models/
│   ├── emotion_model.py    # Experimental emotion model component
│   └── yolo_model.py       # Additional YOLO component
├── utils/
│   ├── data_analyzer.py    # Data analysis helpers
│   ├── detectors.py        # Face and emotion detectors
│   └── video_processor.py  # Video processing for auxiliary components
├── templates/              # Experimental web templates
├── static/                 # CSS, JavaScript, and upload assets
├── Video/                  # Included video and output files
└── yolo_reports/           # Generated JSON reports
```

## System Limitations

- The application currently analyzes video files, not live camera streams.
- It does not provide reliable person tracking or identity recognition.
- The displayed face count represents detections in the current frame, not unique people in the video.
- Emotion estimates are based on simplified visual features, not a trained emotion model.
- `emotion-ferplus-8.onnx` is present in the repository but is not used by the current `app.py` workflow.
- Performance depends on the hardware. YOLO processing is generally slower on CPU than on a supported GPU.
- Detection quality varies with video resolution, face orientation, lighting, and scene clutter.
- The displayed FPS is an approximate real-time processing rate and is not a guaranteed performance level.

## Troubleshooting

### `ModuleNotFoundError`

Activate the virtual environment and reinstall the core packages:

```powershell
python -m pip install "numpy<2" opencv-python Pillow ultralytics torch psutil
```

### The application does not open or reports a `tkinter` error

Use an official Python installation that includes Tkinter. If Tkinter is unavailable, reinstall Python 3.11.

### The model file is missing

Place `yolov8n-face.pt` in the same directory as `app.py`, then restart the application.

### Video saving does not work

- Ensure analysis is running before clicking **Save**.
- Verify that the project directory is writable.
- Try an MP4 or AVI file to test video encoding.

### Processing is slow

- Use lower-resolution video for testing.
- Install a CUDA-compatible PyTorch build when a supported NVIDIA GPU is available.
- CPU-only processing will be slower depending on processor and memory performance.

## Web Interface Note

The repository contains HTML templates, experimental Flask components, and database files, but it does not currently provide a complete web application or a primary Flask route that connects these components. The current primary entry point is the desktop interface in `app.py`.

---

<p align="center">
  This project is an educational and research prototype. Validate its output before using it in any practical context.
</p>
