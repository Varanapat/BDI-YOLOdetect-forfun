# 🚗 BDI-YOLOdetect-forfun

A vehicle detection pipeline using **YOLO26s** — the latest generation of real-time object detection from Ultralytics. This project was built for fun and learning, exploring end-to-end vehicle detection with a modern, NMS-free architecture.

---

## 📌 Overview

This repository contains a Jupyter Notebook (`vehicle_yolo26s_pipeline.ipynb`) that demonstrates a complete pipeline for detecting vehicles in images and/or video using the YOLO26s model — a small (9.5M parameter) variant of the YOLO26 family that balances speed and accuracy.

---

## ✨ Features

- 🔍 Vehicle detection using **YOLO26s** (Small, 9.5M parameters)
- ⚡ End-to-end inference — no Non-Maximum Suppression (NMS) required
- 📓 Clean, step-by-step Jupyter Notebook pipeline
- 🧪 Easy to experiment with different model scales (nano / small / medium)

---

## 🧠 About YOLO26

YOLO26 is Ultralytics' latest generation of real-time vision models (released January 2026). Key highlights:

- **Native end-to-end inference** — directly outputs final predictions without NMS post-processing
- **DFL-Free regression** — removes Distribution Focal Loss for a lighter detection head
- **MuSGD optimizer** — improved training stability
- Up to **43% faster CPU inference** vs. YOLO11n

Model scale used in this project: **YOLO26s** (Small, ~9.5M params)

---

## 📁 Repository Structure

```
BDI-YOLOdetect-forfun/
└── vehicle_yolo26s_pipeline.ipynb   # Main detection pipeline notebook
```

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install ultralytics
```

### Run the Notebook

1. Clone this repository:
   ```bash
   git clone https://github.com/Varanapat/BDI-YOLOdetect-forfun.git
   cd BDI-YOLOdetect-forfun
   ```

2. Open the notebook:
   ```bash
   jupyter notebook vehicle_yolo26s_pipeline.ipynb
   ```

3. Run all cells sequentially.

> 💡 **Tip:** For faster training/inference, run on Google Colab with a GPU (T4 or above).

---

## 📦 Dependencies

| Package | Purpose |
|---|---|
| `ultralytics` | YOLO26 model and inference |
| `torch` | Deep learning backend |
| `opencv-python` | Image/video processing |
| `matplotlib` | Visualization |

Install all at once:
```bash
pip install ultralytics torch opencv-python matplotlib
```

---

## 📊 Model Info

| Model | Params | mAP (COCO) | Inference Speed |
|---|---|---|---|
| YOLO26n | 2.4M | 40.9 | Fastest |
| **YOLO26s** | **9.5M** | **~48+** | **Fast** |
| YOLO26m | 20.4M | ~52+ | Moderate |

*This project uses YOLO26s.*

---

## 🙌 Acknowledgements

- [Ultralytics YOLO26](https://docs.ultralytics.com/models/yolo26) — for the model architecture
- Built for fun and learning 🎉

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
