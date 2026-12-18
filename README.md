
# Deep Learning-Based Surgical Instrument Detection and Multi-Object Tracking

## Overview

This project focuses on detecting and tracking surgical instruments in laparoscopic videos using deep learning and computer vision techniques.

An RT-DETR-L object detection model is trained on the CholecTrack20 dataset to identify seven surgical instrument categories. The detected instruments are then passed to a multi-object tracking framework using Norfair to associate instruments across consecutive video frames and assign tracking IDs.

Four tracking algorithms are compared, and Norfair is selected for the final implementation. The completed pipeline is evaluated on CholecTrack20 videos and additionally tested on Cholec80 videos.

## Objectives

- Detect surgical instruments in laparoscopic videos using deep learning.
- Identify seven surgical instrument categories.
- Track detected instruments across consecutive video frames.
- Compare different multi-object tracking algorithms.
- Generate annotated videos, tracking records, and trajectory visualizations.
- Evaluate detection performance and video processing speed.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Object Detection | RT-DETR-L |
| Object Tracking | Norfair |
| Tracking Algorithms Compared | DeepSORT, Norfair, BoT-SORT, ByteTrack |
| Computer Vision | OpenCV |
| Dataset | CholecTrack20, Cholec80 |

## Surgical Instrument Categories

The detection model identifies the following seven instrument categories:

1. Bipolar
2. Clipper
3. Grasper
4. Hook
5. Irrigator
6. Scissors
7. Specimen-bag

## Dataset

### CholecTrack20
Used for training the object detection model and conducting the primary tracking experiments.

- Training Images: 16,929
- Validation Images: 2,461
- Instrument Categories: 7

### Cholec80
Used for additional testing and qualitative analysis on four videos:

- Video 13
- Video 37
- Video 50
- Video 70

## Methodology

The project follows the workflow below:

1. **Dataset Preparation:** Prepared the CholecTrack20 dataset for object detection training.
2. **Model Training:** Trained the RT-DETR-L object detection model for 20 epochs using an image size of 640 × 640.
3. **Object Detection:** Detected surgical instruments and generated bounding boxes, class labels, and confidence scores.
4. **Tracker Comparison:** Compared DeepSORT, Norfair, BoT-SORT, and ByteTrack using the same detection model.
5. **Object Tracking:** Selected Norfair for the final implementation to associate detected instruments across consecutive frames.
6. **Video Processing:** Generated annotated videos, tracking IDs, frame-level tracking records, and trajectory visualizations.
7. **Evaluation:** Evaluated detection performance and processing speed on the selected test videos.

## Model Performance

The RT-DETR-L detection model achieved the following results on the detection evaluation:

| Metric | Result |
|---|---:|
| Precision | 84.6% |
| Recall | 77.0% |
| mAP@0.5 | 79.95% |
| mAP@0.5:0.95 | 49.1% |

## Tracking and Processing Results

### Tracker Comparison

Four multi-object tracking algorithms were compared on a common 20,000-frame segment of CholecTrack20 VID01.

- DeepSORT
- Norfair
- BoT-SORT
- ByteTrack

Norfair was selected for the final implementation based on the observed tracking statistics.

Norfair achieved approximately 19.70 FPS in the tracker comparison experiment.

### Final Pipeline Performance

The integrated RT-DETR-L and Norfair pipeline achieved:

| Metric | Result |
|---|---:|
| End-to-end Processing Speed (VID01) | 66.05 FPS |
| Throughput-equivalent Time per Frame | 15.14 ms |
| Total Tracking Records | 844,731 |
| Total Track IDs Across Eight Videos | 17,041 |

The final pipeline was tested on eight CholecTrack20 videos:

- VID01
- VID06
- VID07
- VID12
- VID111
- VID25
- VID39
- VID92

Additional qualitative testing was performed on four Cholec80 videos.

**Note:** The 66.05 FPS value represents the combined detection and tracking pipeline throughput on VID01. The 15.14 ms value is its throughput-equivalent time per frame, not an independently measured single-frame latency. The tracker comparison did not establish tracking accuracy using ground-truth tracking metrics.

## Project Outputs

The completed project generates:

- Trained object detection model checkpoint.
- Training and validation performance graphs.
- Precision-recall curve and confusion matrix.
- Tracker comparison results.
- Annotated CholecTrack20 and Cholec80 videos.
- Instrument bounding boxes and class labels.
- Tracking IDs and frame-level tracking records.
- Processing performance measurements.
- Instrument trajectory visualizations.

## Future Work

- Improve instrument detection under occlusion.
- Evaluate tracking accuracy using ground-truth tracking metrics.
- Reduce processing latency.
- Conduct more extensive cross-dataset testing.

## References

1. W. Lv et al., "DETRs Beat YOLOs on Real-time Object Detection," 2023.
2. N. Wojke, A. Bewley, and D. Paulus, "Simple Online and Realtime Tracking with a Deep Association Metric," IEEE ICIP, 2017.
3. Y. Zhang et al., "ByteTrack: Multi-Object Tracking by Associating Every Detection Box," ECCV, 2022.
4. N. Aharon, R. Orfaig, and B.-Z. Bobrovsky, "BoT-SORT: Robust Associations Multi-Pedestrian Tracking," 2022.
5. [Norfair - Lightweight Python Library for Real-Time Multi-Object Tracking](https://github.com/tryolabs/norfair)
6. C. I. Nwoye et al., "CholecTrack20: A Multi-Perspective Tracking Dataset for Surgical Tools," CVPR, 2025.
7. A. P. Twinanda et al., "EndoNet: A Deep Architecture for Recognition Tasks on Laparoscopic Videos," IEEE Transactions on Medical Imaging, 2017.

---

**Developed as part of the IEEE EMBS Research Internship at IIT Kharagpur.**
