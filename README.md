# Motorcycle Helmet Detection Using YOLOv8s

**CSC 126 - Graphics and Visual Computing, Final Project (1st Sem, 2026-2027)**
Caraga State University, College of Computing and Information Sciences

**Authors:** Daniel M. Bantillo and Franzjed Abejay

## Overview
This project trains a YOLOv8s object detection model to detect whether motorcycle riders are wearing a helmet. It has two classes: `helmet` and `no-helmet`.

- Video demo (YouTube): [ADD LINK]
- Documentation: [ADD LINK]

## Dataset
- **Name:** Motorcycle helmet
- **Source:** Roboflow Universe, by carl-michael
- **Original link:** https://universe.roboflow.com/carl-michael/helmet-motorcycle-t7dwz/dataset/1
- **License:** CC BY 4.0
- **Our copy:** forked to our own Roboflow workspace (project `helmet-motorcycle-d7rku`, version 1)
- **Size:** 311 images, 2 classes (`helmet`, `no-helmet`)
- **Split (rebalanced to about 70/20/10):** 218 train / 62 valid / 31 test
- **Preprocessing:** Auto-Orient, Resize to 640x640 (stretch)
- **Augmentation (train set only):** [ADD the exact settings from your Roboflow version page]
- **Export format:** YOLOv8

## Model and Training
| Setting | Value |
|---|---|
| Model | YOLOv8s (`yolov8s.pt`, pretrained) |
| Epochs | 30 |
| Image size | 640 |
| Batch size | 16 |
| Optimizer | auto (AdamW, lr 0.001667) |
| Hardware | Google Colab, NVIDIA T4 GPU |
| Training time | about 5 minutes (0.082 h) |
| Framework | Ultralytics 8.4.250 |

YOLOv8s was chosen because it balances accuracy and speed and trains quickly on a free Colab GPU with a small dataset.

## Validation Results (62 images, 86 objects)
| Class | Precision | Recall | mAP50 | mAP50-95 |
|---|---|---|---|---|
| all | 0.960 | 0.901 | 0.969 | 0.630 |
| helmet | 0.921 | 0.975 | 0.994 | 0.660 |
| no-helmet | 0.999 | 0.826 | 0.944 | 0.599 |

**Inference speed (per image):** 0.7 ms preprocess, 6.1 ms inference, 1.4 ms postprocess.

**Test split (31 images):** [ADD results from `model.val(split="test")`]

## Testing on New Student-Captured Images
[ADD: number of photos/videos, how they were captured, confidence scores, and examples of correct and missed detections.]

**Known limitations:**
- The dataset is small (311 images), so validation scores may be optimistic.
- The model struggles with small or distant riders and crowded street scenes.
- Weak detections can land on wrong objects (for example a headlight or wheel).
- Best results come from close-up images where the rider fills a good part of the frame.

## Repository Contents
```
├── helmet_detection_yolov8.py   # training + inference script
├── best.pt                      # trained weights
├── results/                     # graphs and prediction screenshots
└── README.md
```

## How to Run
1. Install the requirements:
   ```bash
   pip install ultralytics roboflow
   ```
2. Train (a GPU such as Colab T4 is recommended):
   ```bash
   python helmet_detection_yolov8.py
   ```
   The script asks for your Roboflow API key when it runs. Never commit your key.
3. Run inference with the trained weights:
   ```python
   from ultralytics import YOLO
   model = YOLO("best.pt")
   model.predict(source="your_image.jpg", conf=0.25, save=True)
   ```
   For small objects, try `conf=0.10` and `imgsz=1280`.

## Credits
- Dataset: "Motorcycle helmet" by carl-michael, Roboflow Universe, CC BY 4.0
- Model: YOLOv8 by Ultralytics (https://github.com/ultralytics/ultralytics)
- Training platform: Google Colab
