# Stick Figure Dance Company (Webcam + MediaPipe)

Webcam-based adaptation of Project 2 (*The Stick Figure Dance Company*) from the book *Processing 2: Creative Coding Hotshot* by Nikolaus Gradwohl. Instead of a Microsoft Kinect, this project uses a standard webcam with Google MediaPipe Pose Landmarker (Python) and streams landmark data over OSC to a Processing 3D sketch.

## Features

- **Real-time Pose Tracking:** Detects up to 4 people (`num_poses = 4`) using MediaPipe Pose Landmarker (`VIDEO` mode, `lite` model) via OpenCV.
- **OSC Streaming:** Sends 133-argument pose payloads (`/pose`) and compressed JPEG silhouette previews (`/frame`) over UDP (`127.0.0.1:12000`).
- **3D Clone Dance Floor:** Renders the main stick figure alongside 12 clones arranged in a 4x3 grid over an 8x6 color-shifting 3D floor with optional randomized motion delay (< 1200 ms).
- **Audio Reactivity:** Plays `music.mp3` using the Processing Sound library, driving an on-screen volume bar and floor tile brightness.
- **Camera Preview:** Displays a 240x180 green-silhouette webcam preview in the top-left corner.

## Architecture

```mermaid
flowchart LR
    A[Webcam] --> B[Python: OpenCV + MediaPipe Pose Landmarker]
    B -->|/pose & /frame| C[OSC via UDP port 12000]
    C --> D[Processing: oscP5]
    D --> E[Stick Figure & 12 Clones on 3D Floor]
    F[music.mp3] --> G[Processing Sound Library]
    G --> E
```

Both processes run on the same machine. Start the Processing sketch first, then run the Python vision module.

## Requirements

- A webcam
- Python 3.9+ (tested on Python 3.9.6, macOS)
- Processing 4 (tested on 4.5.6) with the following libraries installed via **Sketch > Import Library > Manage Libraries**:
  - **oscP5** (includes `netP5`)
  - **Sound**

## Setup

**macOS / Linux:**

```bash
git clone https://github.com/mhmdjefr/stick-figure-dance-company.git
cd stick-figure-dance-company
python3 -m venv .venv
source .venv/bin/activate
pip install -r vision/requirements.txt

mkdir -p vision/models
curl -fL -o vision/models/pose_landmarker_lite.task \
  https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_lite/float16/latest/pose_landmarker_lite.task
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/mhmdjefr/stick-figure-dance-company.git
cd stick-figure-dance-company
python -m venv .venv
.venv\Scripts\activate
pip install -r vision\requirements.txt

mkdir vision\models
curl.exe -fL -o vision\models\pose_landmarker_lite.task https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_lite/float16/latest/pose_landmarker_lite.task
```

> **Note:** The model file should be around 5.5 MB. Audio files are not included in this repository—place your own `music.mp3` inside the Processing sketch's `data/` folder before running.

## Run & Controls

1. Open `processing/StickFigureDance/StickFigureDance.pde` in Processing and press **Run** (listens on UDP port `12000`).
2. Activate the virtual environment and run the vision module:
   ```bash
   python3 vision/main.py
   ```
3. Allow camera access if prompted by the OS.

**Keyboard Controls (Processing Window):**
- `Space` — Play / pause music (`music.mp3`)
- `D` — Toggle motion delay on clones
- `S` — Save screenshot to `assets/`
- `Q` (OpenCV window) — Quit Python vision module

## OSC Protocol

- **Host / Port:** `127.0.0.1:12000` (UDP)
- **`/pose`:** `person_id` (int) + 33 landmarks × 4 floats (`x`, `y`, `z`, `visibility`) = **133 arguments** per person per frame. Frames are mirrored horizontally in Python.
- **`/frame`:** 160x120 JPEG blob (green segmentation-mask silhouette), sent every 2 frames if size <= 8,500 bytes.

## Known Limitations

- Rendering is 2D (uses normalized `x` and `y`; `z` and world landmarks are not used for depth).
- Lower body (torso and legs) is only drawn when both hips have `visibility > 0.5`.
- Clone size scales with shoulder width per frame, which can cause limb length variations when rotating shoulders.
- Gesture-based triggers (`FR-05`) are not yet implemented.

## Team

**Kelompok 4 - IMPHNEN | TI-3A | Politeknik Negeri Jakarta**

| Name | Student ID | Role |
| :--- | :--- | :--- |
| Muhammad Jeffri | 2507411001 | Project Manager & Integration |
| Muhammad Farrell Adriansyah | 2507411035 | Computer Vision & Data Pipeline (Python) |
| Bintang Putra Adryan | 2507411069 | Graphics & Pose Rendering (Processing) |
| Muhammad Izyan Faris | 2507411034 | Audio & Interaction |
| Rafid Ismail Dwithama | 2507411010 | Testing & Documentation |

## Credits

- *Processing 2: Creative Coding Hotshot* — Nikolaus Gradwohl (Packt Publishing)
- MediaPipe Pose Landmarker — Google
- oscP5 — Andreas Schlegel
