# Subtask 1: Fire and Smoke Detection Using YOLO

## Overview
This module implements an automated early-warning safety monitoring system trained to detect **fire** and **smoke** in images and video streams using **Ultralytics YOLOv8**.

## Dataset Details
* **Source:** Roboflow Universe (`gfo/fire-and-smoke-detector-yykya`, Version 14)
* **Classes:** `fire`, `smoke`
* **Format:** YOLOv8

## Workflow & Methodology
1. **Environment Setup:** Configured PyTorch, Ultralytics YOLO, and Roboflow SDK on Kaggle GPU.
2. **Dataset Preparation:** Downloaded and verified the annotated dataset structure (`train`, `valid`, `test`) and `data.yaml` configuration.
3. **Model Training:** Trained a `YOLOv8n` detection model for **50 epochs** at an image resolution of **640×640**.
4. **Evaluation:** Inspected training curves (`results.png`), confusion matrix, Precision, Recall, and mAP metrics, and extracted `best.pt` and `last.pt` weights.
5. **Video Inference:** Tested the trained `best.pt` weights on unseen fire and smoke videos to generate real-time bounding box predictions.

## Repository Contents
* `Fire_smoke_detection.ipynb` — Complete notebook with code, outputs, and detailed markdown explanations.
* `best.pt` — Best-performing trained model weights.
* `output_fire_smoke_1.avi` / `output_fire_smoke_2.avi` — Predicted output videos showing detected fire and smoke bounding boxes.
