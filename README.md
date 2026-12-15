# AI-Powered Face and Emotion Analysis System

A desktop prototype for analyzing video files. The application uses YOLO to detect faces and provides approximate emotion estimates, live processing statistics, and annotated video output.

> **Disclaimer:** Emotion classification in this application is based on simple visual indicators, not a reliable, scientific, or medical model. Do not use its results to make consequential decisions about individuals.

## Features

- Select a video file from the local device.
- Detect faces with the local YOLO model `yolov8n-face.pt`.
- Display the video with face bounding boxes and emotion estimates during processing.
- Show processing progress, frame rate, and statistics in the interface.
- Save an annotated MP4 copy using the **Save** button while analysis is running.

Supported video extensions are MP4, AVI, MOV, MKV, WMV, and FLV. The 100 MB upload limit mentioned in some project files applies to the early-stage web interface and is not enforced by the desktop application.

## Requirements

- Windows
- Python 3.11
- Application packages: OpenCV, NumPy, Pillow, PyTorch, Ultralytics, and psutil
- The `yolov8n-face.pt` model file in the project directory

## Running on Windows

Open PowerShell in the project directory, then run:

```powershell
$env:PYTHONPATH = "$PWD\venv\Lib\site-packages"
& "$env:LOCALAPPDATA\Programs\Python\Python311\python.exe" .\app.py
```

This command relies on Python 3.11 and the `venv\Lib\site-packages` package directory in the current local copy. The included virtual environment contains paths from another machine, so it should not be launched directly with `venv\Scripts\python.exe`.

After the application opens:

1. Click **Load** and select a video file.
2. Click **Start** to begin analysis.
3. Click **Stop** to halt analysis before the video finishes, if needed.
4. To save the processed video, click **Save** after analysis starts. A file named `output_<timestamp>.mp4` will be created in the current working directory.

> **For installation on a new machine:** The instructions above are tailored to the environment included in this copy. The `requirements.txt` file contains duplicate entries and numerous version constraints, and it has not been verified by installing it in a clean environment with `pip install -r requirements.txt`. A new environment setup should be tested before adopting a general installation method.

## Analysis Method and Result Limitations

- The application analyzes video files, not a live camera stream.
- `app.py` uses the `yolov8n-face.pt` face-detection model and displays up to the three largest faces in each frame.
- Emotion estimates are calculated from brightness, contrast, and texture in image regions. The application does not currently use `emotion-ferplus-8.onnx` for emotion classification.
- The displayed values are processing-time estimates and do not represent reliable person identity tracking or a count of unique individuals in the video.
- Face detection requires suitable processing resources. The application can run on a CPU, but it may be slower than expected without a GPU.

## Project Structure

```text
app.py                  Desktop interface and video processing
config.py               Initial configuration for Flask components
requirements.txt        Project dependency list
yolov8n-face.pt         Face model used by app.py
yolov8n.pt              Additional YOLO model for supporting components
database/               Database models and configuration
models/                 Additional analysis models and components
utils/                  Video processing and analysis utilities
templates/              HTML templates for an early-stage web interface
static/                 CSS, JavaScript, and upload files
Video/                  Videos and outputs included in the current copy
```

## Web Interface Note

The project contains HTML templates and some supporting Flask components, but it does not currently provide a complete entry point or Flask routes that connect them to a working interface. The available application entry point is the desktop interface in `app.py`.
