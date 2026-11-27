# Subtask 3: VisionEye Object Mapping Using YOLOv8

## 📌 Overview
This project implements **Ultralytics VisionEye** using a pretrained **YOLOv8n** model (`yolov8n.pt`) to detect, track, and visually map objects relative to a fixed focal viewpoint (`vision_point`) in a video stream. VisionEye draws direct visual lines from the defined camera focal point to the center of each detected bounding box, simulating spatial monitoring and directional focus.

---

## ⚙️ Configuration & Parameters
* **Model:** `yolov8n.pt` (YOLOv8 Nano pretrained on COCO)
* **Input Video:** `People_Walking_2.mp4` (`3840x2160` 4K resolution, `1,165` frames)
* **Filtered Classes:** `0` (`person`), `2` (`car`)
* **Focal Viewpoint (`vision_point`):** `(1920, 2160)` — Bottom-center of the frame (`w // 2, h`)
* **Output Video:** `visioneye_output.mp4` (re-encoded to H.264 `visioneye_display.mp4` for embedded notebook playback)

---

## 🛠️ Workflow
1. **Environment Setup:** Installed `ultralytics` and imported `cv2` along with `ultralytics.solutions.VisionEye`.
2. **Video Ingestion:** Loaded the input video using OpenCV (`cv2.VideoCapture`) and extracted frame width, height, and FPS to configure `cv2.VideoWriter`.
3. **VisionEye Initialization:** Configured `solutions.VisionEye` with class filtering (`[0, 2]`) and set `vision_point` to the bottom-center of the frame.
4. **Frame-by-Frame Processing:** Processed all `1,165` frames, mapping detected pedestrians to the focal point in real time (~3–4 ms inference time per frame).
5. **Visualization:** Re-encoded the processed video to `libx264` and embedded it directly inside the Jupyter Notebook (`Mohamed_Hossam_visioneye_mapping.ipynb`).

---

## 📂 Repository Contents
* `Mohamed_Hossam_visioneye_mapping.ipynb`: Complete Kaggle/Jupyter notebook containing code, step-by-step explanations, and embedded output video.
* `README.md`: Documentation summarizing the task setup, parameters, and results.

---

## 🚀 How to Run
1. Install dependencies:
   ```bash
   pip install ultralytics opencv-python
