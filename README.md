# Driver Drowsiness Detection System (Computer Vision)

> **Note:** This repository contains a **project template** for a driver drowsiness detection system.
> Only keep claims (results, screenshots, dates) that are **true for your work**. If you are rebuilding
> the project after losing files, use this template to re-implement and document it.

## Overview
This project detects signs of driver fatigue from a live webcam feed or a video file by:
- detecting a face
- locating facial landmarks (eyes)
- computing **Eye Aspect Ratio (EAR)**
- raising an **alert** when EAR stays below a threshold for a sustained number of frames

## Features
- Real-time webcam mode
- Optional video-file mode
- EAR-based fatigue scoring with tunable thresholds
- Simple on-screen alerting

## Tech Stack
Python, OpenCV, NumPy, dlib (facial landmarks)

## Repository Structure
```
driver-drowsiness-detection/
  src/
    main.py
    drowsiness.py
    utils.py
  assets/
    screenshots/         # add your screenshots here
  docs/
    report.md            # short academic-style report (edit)
    poster.md            # optional poster outline (edit)
  requirements.txt
  .gitignore
```

## Setup
1. Install Python 3.10+ (3.11 is fine)
2. Create and activate a virtual environment (recommended)
3. Install dependencies:
```bash
pip install -r requirements.txt
```

### Important: dlib installation
If `pip install dlib` fails on Windows, install Visual Studio Build Tools or use a prebuilt wheel.
(You can still keep the repo public even if you haven’t installed dlib yet.)

## Run
Webcam mode:
```bash
python src/main.py
```

Video mode:
```bash
python src/main.py --video path/to/video.mp4
```

## Parameters (in src/drowsiness.py)
- `EAR_THRESHOLD`: below this value, eyes are considered "closed"
- `CONSEC_FRAMES`: number of consecutive frames below threshold to trigger alert

## Academic Context
Developed as a Computer Science course project at Southeast Missouri State University.

## License
MIT (optional)
