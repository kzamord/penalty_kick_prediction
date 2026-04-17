# ⚽ Penalty Kick Prediction — Pose Estimation with YOLOv8

A computer vision project that analyzes penalty kicks using human pose estimation. It detects players by shirt color, tracks the ball, extracts biomechanical features (knee angles), and **predicts the goalkeeper's dive direction** before the kick happens.

---

## 🎯 Project Overview

This project processes a video of a penalty kick and produces:

- **Player detection** — Identifies the Shooter and the Goalkeeper based on shirt color (red vs white) using HSV color masking
- **Ball tracking** — Detects the ball frame-by-frame and draws its trajectory with a motion trail
- **Pose estimation** — Extracts keypoints (hips, knees, ankles) for both players using YOLOv8-pose
- **Kick detection** — Automatically finds the frame where the ball is struck
- **Dive prediction** — Predicts the goalkeeper's dive direction (LEFT / CENTER / RIGHT) from knee angle asymmetry in the 0.5s window before the kick
- **Result validation** — Compares the prediction against the goalkeeper's actual post-kick movement (center of mass tracking)

---

## 🧠 How the Prediction Works

The prediction is based on a biomechanical observation:

> In the 500ms before a penalty kick, the goalkeeper loads weight on one leg.  
> The **more bent knee** (smaller angle) indicates the **push-off leg**, meaning the goalkeeper will dive **to the opposite side**.

| Condition | Prediction |
|---|---|
| Right knee more bent than left | Dive **LEFT** |
| Left knee more bent than right | Dive **RIGHT** |
| Difference < 5° threshold | **CENTER** |

---

## 🛠️ Tech Stack

| Tool | Usage |
|---|---|
| [YOLOv8-pose](https://github.com/ultralytics/ultralytics) (`yolov8m-pose.pt`) | Human pose estimation & keypoint extraction |
| [YOLOv8](https://github.com/ultralytics/ultralytics) (`yolov8m.pt`) | Ball detection (class 32 = sports ball) |
| OpenCV | Video I/O, drawing, HSV color detection |
| NumPy | Angle calculation, signal processing |
| Matplotlib | Trajectory and angle charts |

---

## 📁 Repository Structure

```
penalty-kick-prediction/
│
├── PoseEstimationNotebook.ipynb   # Main notebook (run on Google Colab)
├── requirements.txt               # Python dependencies
├── README.md                      # This file
└── assets/
    └── demo_output.png            # Example output chart (optional)
```

---

## 🚀 Getting Started

### Run on Google Colab (recommended)

1. Open `PoseEstimationNotebook.ipynb` in [Google Colab](https://colab.research.google.com/)
2. Upload your penalty kick video and rename it `Penalty_shot_3.mp4` (or update the path in the notebook)
3. Run all cells — the models (`yolov8m-pose.pt` and `yolov8m.pt`) are downloaded automatically

### Run locally

```bash
git clone https://github.com/YOUR_USERNAME/penalty-kick-prediction.git
cd penalty-kick-prediction
pip install -r requirements.txt
jupyter notebook PoseEstimationNotebook.ipynb
```

> ⚠️ A GPU is strongly recommended for real-time inference speed.

---

## 📊 Output

The notebook generates:

1. **Annotated video** — `Penalty_shot_full_analysis.mp4`  
   Each player is labeled (Shooter / Goalkeeper) with their bounding box, keypoints, and live knee angles overlaid per frame.

2. **Analysis charts** — `full_analysis_graphs.png`
   - **Graph 1**: Ball trajectory (normalized position) + ball speed over time
   - **Graph 2**: Goalkeeper knee angles over time, with the prediction window highlighted and the final verdict (Predicted vs Actual)

---

## 📌 Example Results

> *"A few seconds before the penalty kick, the goalkeeper's right leg bends to almost 100° while the left remains nearly straight — indicating a preparation to dive to the shooter's left."*

---

## 📋 Requirements

```
ultralytics
opencv-python
numpy
matplotlib
```

See `requirements.txt` for pinned versions.

---

## 🤝 Acknowledgements

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) for the pose and object detection models
- [MediaPipe](https://mediapipe.dev/) — mentioned as initial inspiration in the notebook
- This project was developed as part of a sports analytics exercise focused on improving performance analysis in football

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
