# 👁️ YOLO Computer Vision Projects

A collection of end-to-end **Computer Vision** projects built with **Ultralytics YOLOv8**, covering custom object detection, multi-object tracking, line-based object counting, and bird's-eye spatial mapping.

---

## 📂 Projects Overview

| # | Project | Description | Key Capabilities |
| :-: | :--- | :--- | :--- |
| **1** | **[Fire & Smoke Detection](./Fire_Smoke_Detection)** | Real-time hazard detection model trained on custom fire and smoke datasets. | Custom YOLOv8 training, video inference, early warning detection (`best.pt`) |
| **2** | **[Neural Ocean (Marine Debris)](./Neural-Ocean)** | Underwater trash and marine debris detection across 15 object classes (`832×832` resolution). | High-res `YOLOv8n` fine-tuning, `71.1% mAP@50`, confusion matrix & PR analysis |
| **3** | **[Object Counting](./Object_Counting)** | Automated multi-class vehicle counting across defined regions of interest (ROI). | `ByteTrack` tracking, directional In/Out counting (`cars`, `trucks`, `trains`) |
| **4** | **[VisionEye Object Mapping](./VisionEye%20Object%20Mapping)** | Spatial object localization and top-down / bird's-eye coordinate mapping in video streams. | Real-time object tracking, spatial transformation, visual overlay |

---

## 🛠️ Tech Stack
- **Core Framework:** Ultralytics YOLOv8 (`PyTorch`)
- **Computer Vision & Video Processing:** OpenCV (`cv2`), Supervision / Ultralytics Solutions
- **Tracking & Analytics:** ByteTrack, NumPy, Matplotlib, Seaborn
- **Environment:** Kaggle GPU Notebooks & Python 3

---

## 🚀 Getting Started
1. Clone this repository:
   ```bash
   git clone [https://github.com/MhmdHossam4/YOLO-Computer-Vision_Projects.git](https://github.com/MhmdHossam4/YOLO-Computer-Vision_Projects.git)
   cd YOLO-Computer-Vision_Projects
