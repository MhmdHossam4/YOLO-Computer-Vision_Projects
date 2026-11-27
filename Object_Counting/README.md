# 🚗 Vehicle Detection, Tracking & Counting using YOLOv8

An automated multi-class vehicle detection, tracking, and directional counting pipeline built with **Ultralytics YOLOv8**, **ByteTrack**, and **OpenCV** to monitor traffic flow across a defined Region of Interest (ROI).

---

## 📋 Overview
Accurately counting moving vehicles in video streams requires reliable object detection combined with persistent multi-object tracking across frames. This project uses a pretrained **`YOLOv8n`** model paired with **`ByteTrack`** and Ultralytics **`ObjectCounter`** to detect, track, and count directional (`In` / `Out`) vehicle movements across a horizontal counting region.

---

## ⚙️ Pipeline Configuration
| Parameter | Value |
| :--- | :--- |
| **Detection Model** | `YOLOv8n` (`yolov8n.pt`) |
| **Tracking Algorithm** | `ByteTrack` (`bytetrack.yaml`) |
| **Target Classes (COCO)** | `1` (Bicycle), `2` (Car), `3` (Motorcycle), `5` (Bus), `7` (Truck) |
| **Confidence Threshold (`conf`)** | `0.15` |
| **Counting Line / Region** | `[(300, 460), (1100, 460)]` |
| **Output** | Annotated video (`output.mp4`) with bounding boxes, tracking IDs, and live `In`/`Out` counters |

---

## 📊 Sample Counting Results
Running the pipeline on the test traffic video produced accurate directional vehicle counts across multiple vehicle categories (`cars`, `trucks`, and `trains`):

| Direction | Total Count |
| :--- | :---: |
| **In** | **9** |
| **Out** | **6** |

---

## 🚀 Usage
1. Clone the repository and navigate to the `Object_Counting` folder:
   ```bash
   git clone [https://github.com/MhmdHossam4/YOLO-Computer-Vision_Projects.git](https://github.com/MhmdHossam4/YOLO-Computer-Vision_Projects.git)
   cd YOLO-Computer-Vision_Projects/Object_Counting
