# Detection of Colorectal Polyps Using YOLO and Faster R-CNN

A deep learning project that detects colorectal polyps in colonoscopy images and compares two object detection approaches: **YOLOv8s** (one-stage) and **Faster R-CNN** (two-stage).

This work was carried out as a Master's project in Information Technology at the Department of Computer Science, University of Ilorin, Nigeria.

---

## Overview

Colorectal cancer often starts as a polyp, a small growth on the inner lining of the colon. Finding and removing polyps early greatly reduces the risk of cancer, but polyps can be missed during colonoscopy because of their varied size, shape, and appearance.

This project trains and evaluates two object detection models to locate polyps automatically, and compares them on accuracy and inference speed to see which is better suited to real-time clinical assistance.

## Objectives

- Train a YOLOv8s model to detect polyps in colonoscopy images.
- Train a Faster R-CNN model on the same task.
- Compare both models using mAP@0.50, precision, recall, F1-score, and inference time.
- Identify which model offers the better balance of accuracy and speed.

## Dataset

- **Name:** Kvasir-SEG
- **Content:** Colonoscopy images of polyps with corresponding annotations.
- **Source:** https://datasets.simula.no/kvasir-seg/

> The dataset is not included in this repository. Please download it from the official link above.

## Models

| | YOLOv8s | Faster R-CNN |
|---|---|---|
| Type | One-stage detector | Two-stage detector |
| Epochs | 50 | 15 |
| Data split | 70 / 20 / 10 | 80 / 20 |

**Training environment:** Google Colab with an NVIDIA T4 GPU.

## Results

| Metric | YOLOv8s | Faster R-CNN |
|---|---|---|
| mAP@0.50 | **0.97** | 0.43 |
| Precision | **0.94** | 0.52 |
| Recall | **0.88** | 0.83 |
| F1-Score | **0.91** | 0.64 |
| Inference time | **10.8 ms** | 86.5 ms |

![Accuracy metrics comparison](images/accuracy_comparison.png)

YOLOv8s outperformed Faster R-CNN on every metric and ran about eight times faster, making it the stronger candidate for real-time polyp detection in this study.

## Sample Images

### YOLOv8s

![YOLOv8s sample images](images/yolo_sample_images.png)

### Faster R-CNN Detections

![Faster R-CNN detections](images/faster_rcnn_detections.png)


## Technologies Used

- Python
- PyTorch / TorchVision
- Ultralytics YOLOv8
- Google Colab (NVIDIA T4 GPU)

## Limitations

- Faster R-CNN was trained for fewer epochs than YOLOv8s, so the comparison reflects each model under the training setup used here.
- The two models used different data splits.
- Results are based on a single dataset and have not been clinically validated.

## Author

**John**
MSc Information Technology, University of Ilorin
Supervisor: Prof. Tinuke O. Oladele

## Acknowledgements

- Kvasir-SEG dataset creators (Simula Research Laboratory)
- Ultralytics for the YOLOv8 framework

## Disclaimer

This project is for academic and research purposes only. It is not a certified medical device and must not be used for clinical diagnosis.
