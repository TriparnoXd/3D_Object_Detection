<div align="center">

# YOLO11 3D Object Detection

<p>
  <em>Real-time 3D perception — from pixels to spatial intelligence</em>
</p>

<img width="100%" src="https://github.com/user-attachments/assets/a70280e0-653a-4948-b61b-d125f31dbf69" />

</div>

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8%2B-306998?style=flat-square&logo=python&logoColor=ffd43b)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Ultralytics](https://img.shields.io/badge/Ultralytics-YOLO-F5F5F5?style=flat-square&logo=ultralytics&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-4CAF50?style=flat-square)

</div>

---

## What is this?

A computer vision application that uses YOLOv11 for object detection, Depth Anything v2 for depth estimation, and projects 2D detections into **real 3D space** — visualizing objects as oriented bounding boxes in a Bird's Eye View (BEV).

Built upon the excellent tutorials of [Nicolai Nielsen](https://www.youtube.com/watch?v=wAKmKsZ9PSw).

---

## Key Capabilities

| Capability | Detail |
|---|---|
| **Real-time Detection** | YOLOv11 running at native speed |
| **Monocular Depth** | Depth Anything v2 — no LiDAR required |
| **3D Bounding Boxes** | Full 6-DoF oriented boxes in world space |
| **Bird's Eye View** | Top-down spatial visualization |
| **Multi-object Tracking** | Objects tracked across frames |
| **Tunable Performance** | Frame skipping, resolution scaling, depth caching |

---

## Quick Start

```bash
# Clone the repo
git clone https://github.com/pakagronglb/yolo11-3d-object-detection.git
cd yolo11-3d-object-detection

# Create a virtual environment
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
pip install torch torchvision
```

### Run

```bash
python run.py --source 0                # webcam
python run.py --source video.mp4       # video file
```

### Tune Performance

```bash
# Lower-end hardware
python run.py --device cpu --skip 2 --scale 0.5 --depth_scale 0.3
```

---

## Command-line Options

| Flag | Default | Description |
|---|---|---|
| `--source` | `0` | Input source — `0` for webcam, or path to video |
| `--output` | `output.mp4` | Output video path |
| `--device` | `cpu` | Device — `cpu`, `cuda`, or `mps` |
| `--model` | `medium` | YOLO size — `nano`, `small`, `medium`, `large`, `extra_large` |
| `--conf` | `0.25` | Confidence threshold |
| `--skip` | `0` | Frame skip value |
| `--scale` | `1.0` | Processing scale (smaller = faster) |
| `--depth_scale` | `1.0` | Depth estimation scale |

---

## How It Works

```
[Video Frame]
    │
    ▼
┌──────────────┐     ┌───────────────┐
│  YOLOv11     │     │ Depth Anything│
│  Object      │     │  v2           │
│  Detection   │     │ Depth Map     │
└──────┬───────┘     └───────┬───────┘
       │                     │
       └────────┬────────────┘
                ▼
        ┌─────────────┐
        │  3D Box     │
        │  Projection │
        └──────┬──────┘
               │
    ┌──────────┴──────────┐
    ▼                     ▼
┌────────┐         ┌────────────┐
│  RGB   │         │ Bird's Eye │
│  View  │         │   View    │
└────────┘         └────────────┘
```

**1. Detect** — YOLOv11 identifies objects per frame
**2. Estimate Depth** — Depth Anything v2 generates a dense depth map
**3. Project** — 2D boxes are lifted into 3D using camera intrinsics
**4. Track** — Objects associated across frames with tracking
**5. Visualize** — 3D boxes overlaid on RGB + BEV top-down view

---

## Project Structure

```
.
├── run.py              # Application entry point
├── detection_model.py  # YOLO wrapper
├── depth_model.py      # Depth Anything v2 wrapper
├── bbox3d_utils.py     # 3D box geometry & projection
└── requirements.txt   # Python dependencies
```

---

## Performance Tips

- **Frame Skipping** — Set `--skip 2` to process 1-in-3 frames, dramatically increasing FPS
- **Resolution Scaling** — `--scale 0.5` halves resolution in both dimensions (4× faster)
- **Depth Caching** — The pipeline caches depth maps for similar frames automatically
- **Device** — Use `--device cuda` on a GPU for the best throughput

---

## Credits

Inspired by the computer vision tutorials of [Nicolai Nielsen](https://www.youtube.com/watch?v=wAKmKsZ9PSw).

---

## License

MIT — see [LICENSE](LICENSE) for details.
