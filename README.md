# 🌊 Marine Debris Detection using YOLOv8

## Overview

This project presents a deep learning--based system for marine debris
detection using YOLOv8, focusing on improving detection performance
through data augmentation and class imbalance handling.

## Objectives

-   Build an accurate object detection model for marine debris\
-   Address class imbalance using augmentation and oversampling\
-   Improve minority class detection (Glass, Metal)\
-   Compare Original vs Augmented dataset performance

## Technologies

Python, PyTorch, YOLOv8, OpenCV, Albumentations

## Results

-   mAP@0.5 improved from 0.564 → 0.706\
-   mAP@0.5:0.95 improved from 0.373 → 0.554\
-   Recall improved significantly

## How to Run

pip install ultralytics opencv-python matplotlib seaborn albumentations\
yolo detect train data=data.yaml model=yolov8n.pt epochs=100 imgsz=640

## Author

Wai Phu Paing
