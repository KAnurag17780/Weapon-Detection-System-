# Real-Time Weapon Detection in Low-Light Surveillance Using YOLOv8 and CLAHE

## Overview

Weapon detection is a critical component of modern surveillance systems used in public spaces, transportation hubs, commercial buildings, and other security-sensitive environments. Although current object detection models perform well under standard lighting conditions, their performance often decreases significantly in low-light environments such as nighttime surveillance, parking lots, underground facilities, and poorly illuminated corridors.

This project presents a real-time weapon detection system based on YOLOv8 combined with Contrast Limited Adaptive Histogram Equalization (CLAHE). The CLAHE preprocessing technique enhances image contrast in dark scenes before object detection, allowing the model to extract more meaningful features and improve detection accuracy under challenging lighting conditions.

The system is capable of detecting weapons in both images and real-time video streams, making it suitable for CCTV-based surveillance applications.

---

## Features

* Real-time weapon detection using YOLOv8
* Low-light image enhancement using CLAHE
* Detection of multiple weapon categories
* Support for image, video, and webcam inputs
* Improved detection performance in dark environments
* Comparison with YOLOv5 baseline model
* Suitable for surveillance and security applications

---

## Weapon Classes

The model is trained to detect the following weapon categories:

* Grenade
* Knife
* Pistol
* Rifle
* Missile

---

## Dataset

The dataset used for this project was obtained from Roboflow Universe.

**Dataset Link:**
https://universe.roboflow.com/test-7awfy/weapon-detection-f1lih

### Dataset Statistics

| Split      | Images |
| ---------- | ------ |
| Training   | 7,182  |
| Validation | 1,815  |
| Testing    | 636    |
| Total      | 9,633  |

The dataset contains annotated images belonging to five weapon categories and was exported in YOLO format for training and evaluation.

---

## Methodology

### CLAHE-Based Image Enhancement

Low-light images often contain poor contrast, making object detection difficult. To address this issue, CLAHE is applied as a preprocessing step before passing images to the detector.

Processing steps:

1. Convert image from BGR to LAB color space.
2. Extract the luminance channel.
3. Apply CLAHE to enhance local contrast.
4. Merge channels and reconstruct the image.
5. Pass the enhanced image to YOLOv8 for detection.

### YOLOv8 Object Detection

The enhanced images are used to train and evaluate a YOLOv8s model.

Training Configuration:

| Parameter  | Value     |
| ---------- | --------- |
| Model      | YOLOv8s   |
| Epochs     | 20        |
| Image Size | 640 × 640 |
| Batch Size | 16        |
| Optimizer  | AdamW     |
| Classes    | 5         |

---

## System Architecture

```text
Input Image / Video
        │
        ▼
CLAHE Enhancement
        │
        ▼
YOLOv8 Detection
        │
        ▼
Bounding Boxes and Labels
        │
        ▼
Detection Results
```

---

## Results

### Overall Performance

| Metric    | Score |
| --------- | ----- |
| Precision | 0.824 |
| Recall    | 0.675 |
| mAP@50    | 0.774 |
| mAP@50-95 | 0.544 |

### Class-wise Performance (mAP@50)

| Class   | Score |
| ------- | ----- |
| Grenade | 0.845 |
| Knife   | 0.657 |
| Pistol  | 0.783 |
| Rifle   | 0.811 |
| Overall | 0.774 |

The model achieved its highest performance on grenade detection while maintaining strong overall performance across all weapon categories.

---

## Comparison with YOLOv5

| Metric    | YOLOv5 | YOLOv8 + CLAHE |
| --------- | ------ | -------------- |
| Precision | 0.788  | 0.824          |
| Recall    | 0.647  | 0.675          |
| mAP@50    | 0.741  | 0.774          |
| mAP@50-95 | 0.519  | 0.544          |

The proposed YOLOv8 + CLAHE approach outperformed the YOLOv5 baseline across all evaluation metrics, demonstrating the effectiveness of combining image enhancement with modern object detection techniques.

---

## Technologies Used

* Python
* YOLOv8 (Ultralytics)
* OpenCV
* NumPy
* Matplotlib
* Roboflow
* Google Colab

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/weapon-detection-yolov8-clahe.git
cd weapon-detection-yolov8-clahe
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Project Structure

```text
weapon-detection-yolov8-clahe/
│
├── dataset/
│   ├── train/
│   ├── valid/
│   └── test/
│
├── models/
│   └── best.pt
│
├── scripts/
│   ├── train.py
│   ├── detect.py
│   └── clahe.py
│
├── results/
│   ├── confusion_matrix.png
│   ├── results.png
│   └── comparison_results.png
│
├── README.md
├── requirements.txt
└── notebooks/
```

---

## Usage

### Train the Model

```bash
python train.py
```

### Run Detection on an Image

```bash
python detect.py --source image.jpg
```

### Run Detection on a Video

```bash
python detect.py --source video.mp4
```

### Run Detection Using Webcam

```bash
python detect.py --source 0
```

---

## Applications

* CCTV Surveillance Systems
* Public Safety Monitoring
* Transportation Security
* Smart City Infrastructure
* Restricted Area Monitoring
* Security Screening Systems

---

## Future Work

* Expand the dataset with additional weapon categories.
* Deploy the model on edge devices such as Jetson Nano and Raspberry Pi.
* Integrate object tracking for continuous monitoring.
* Develop a web-based monitoring dashboard.
* Explore advanced low-light enhancement methods.

---

## Conclusion

This project demonstrates that integrating CLAHE with YOLOv8 improves weapon detection performance in low-light surveillance environments. The proposed approach achieved a mAP@50 of 0.774, outperforming the YOLOv5 baseline while maintaining real-time detection capability. The results highlight the effectiveness of combining traditional image processing techniques with modern deep learning models for practical surveillance applications.

