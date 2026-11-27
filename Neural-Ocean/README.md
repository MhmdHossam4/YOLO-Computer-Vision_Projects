# 🌊 Underwater Marine Debris Detection using YOLOv8

An end-to-end custom object detection pipeline built with **Ultralytics YOLOv8** to detect and classify underwater trash and marine debris across **15 classes** using the **Neural Ocean** dataset.

---

## 📋 Overview
Underwater object detection poses unique challenges such as low visibility, light scattering, color distortion, and partial occlusion of small debris items. In this project, a lightweight **`YOLOv8n`** model is fine-tuned at a high input resolution (`832×832`) to accurately localize and classify marine pollutants in underwater imagery.

---

## 🗂️ Dataset
- **Source:** Neural Ocean Dataset (via Roboflow, YOLOv8 format)
- **Input Resolution:** `832 × 832`
- **Number of Classes:** `15` marine debris & underwater object categories (`cellphone`, `pbag`, `pbottle`, `metal`, `mask`, `glove`, `net`, `tire`, etc.)

---

## ⚙️ Training Configuration
| Parameter | Value |
| :--- | :--- |
| **Model Architecture** | `YOLOv8n` (Nano) |
| **Image Size (`imgsz`)** | `832` |
| **Epochs** | `25` |
| **Initial Learning Rate (`lr0`)** | `0.001` |
| **Early Stopping (`patience`)** | `10` |
| **Environment** | Kaggle GPU Notebook |

---

## 📊 Validation Results
The trained model achieved strong detection performance across underwater debris classes on the validation set:

| Metric | Score |
| :--- | :---: |
| **mAP@50** | **71.1%** |
| **mAP@50-95** | **48.2%** |

### Key Highlights
- High precision and recall on distinct debris items such as plastic bags (`pbag`) and electronic waste (`cellphone`), exceeding **95% AP@50**.
- Smooth convergence across box, classification, and DFL losses with strong generalization confirmed via the normalized confusion matrix and PR curves.

---

## 🚀 Usage
1. Clone the repository and navigate to this project folder.
2. Open the Jupyter Notebook (`.ipynb`) in Kaggle, Google Colab, or locally.
3. Add your Roboflow API key in the dataset download cell (`api_key="YOUR_ROBOFLOW_API_KEY"`) to fetch the dataset and reproduce training or evaluation.

---

## 🛠️ Tech Stack
- **Python 3**
- **Ultralytics YOLOv8**
- **PyTorch**
- **Roboflow**
- **OpenCV / Matplotlib**
