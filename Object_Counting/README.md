# Vehicle Detection & Counting using YOLOv8

This folder contains the implementation of a vehicle detection, tracking, and counting pipeline using **YOLOv8** (`ultralytics`), **ByteTrack**, and **OpenCV**.

## Overview
- **Model:** YOLOv8 (`yolov8s.pt`)
- **Tracker:** ByteTrack (`bytetrack.yaml`)
- **Target Classes:** Bicycle, Car, Motorcycle, Bus, and Truck (COCO classes `[1, 2, 3, 5, 7]`)
- **Output:** Annotated video displaying bounding boxes, tracking IDs, and total vehicle counts across a defined counting region.
