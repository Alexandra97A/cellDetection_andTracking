# cellDetection_andTracking
DIC cell images are processed to identify cell, classify into mitotic/interphasic and track their movement throughout lab experiments.

# 🧬 Cell Segmentation, Detection & Tracking in Label-free DIC Microscopy  
*A Deep Learning Approach to Understanding U2OS Cell Mitosis*

---

## 📖 Overview

Live cell microscopy is an essential step in analysing the response of cells to certain drugs which lead to advancements in finding a cure for deadly diseases such as cancer, and one of the most fascinating processes to study is **cell division (mitosis)**. In this project, we tackle the **difficult challenge of detecting and tracking mitotic and interphasic U2OS cells** using *raw Differential Interference Contrast (DIC) microscopy images*.

![mitosis_gif](https://github.com/user-attachments/assets/66694fd2-dcc4-4843-bf6c-1ad186fea9b4)

Unlike fluorescence imaging, DIC microscopy is **label-free** and non-invasive, but it comes with trade-offs:  
- Low contrast,  
- Uneven illumination,  
- Morphological and intensity variations between cells.

Our goal is to **detect mitotic events, follow cell lineages, and quantify mitotic durations**. To achieve this, we combined **modern deep learning detectors (YOLOv4, YOLOX) with tracking algorithms (DeepSORT)** and applied creative preprocessing, augmentation, and annotation strategies.

This repository documents the **journey, methods, and insights**—designed for both **computer vision researchers** and **biologists** interested in using AI to push the frontiers of microscopy-based cell analysis.

---

## 🎯 Problem Statement

- **Input**: Time-lapse DIC videos of human osteosarcoma U2OS cells in fields A, B, C, D, E, and T.  
- **Task**: Detect cells (mitotic vs. interphasic), track identities across frames, and reconstruct cell lineages after division.  
- **Challenges**:  
  - Strong **class imbalance** (interphasic ≫ mitotic).
  - **Low image contrast** and **non-uniform illumination** across fields.
  - Cell division introduces a **non-standard tracking problem**—one ID must split into two.

---

## 🛠️ Methods
<img width="2785" height="944" alt="workflow" src="https://github.com/user-attachments/assets/fb0b809d-2d3d-4c73-a4b3-cd0aa5d5d462" />

### 🔬 Dataset & Annotations
- ~408 frames, 400×320 px, with **5323 annotated cells**.
- Two annotation types:
  - **Segmentation masks** (pixel-wise), refined in *ilastik*.
  - **Bounding boxes** (YOLO & VOC formats), drawn in *Make Sense*.
- Tracking ground truths built manually by assigning unique **track IDs** frame by frame.

### ⚡ Preprocessing
- Used **CLAHE (Contrast Limited Adaptive Histogram Equalization)** to mitigate low contrast and uneven illumination.
- Outperformed traditional histogram equalization which overly increased dark pixels.

### 🧠 Detection Models
- **YOLOv4**:  
  - Backbone: *Darknet53*, Neck: *PANet*.
  - Used **Mosaic** augmentation, DropBlock regularization, MISH activation.
  - Custom configs for 2 classes (interphasic, mitotic).
- **YOLOX**:  
  - Introduced a **decoupled head** and SPP to improve convergence.
  - Supported **MixUp** and Mosaic augmentations.

### 🎥 Tracking
- **DeepSORT** added to handle cell identities.
- Key features:
  - Kalman filter predictions of motion,
  - Hungarian algorithm for optimal detection–track assignment,
  - Appearance descriptors to re-identify occluded cells.
- Adaptations for biology:
  - Handle **cell splitting events**,
  - Tolerate **rapid displacements** between frames (5–7 min apart).

### 🌱 Lineage Reconstruction
Post-processing step: linking mother-to-daughter cells based on mitotic transitions → used for lineage tracking and mitotic duration analysis.

---

## 📊 Results

### Detection

<img width="2192" height="1158" alt="detection" src="https://github.com/user-attachments/assets/d65aa8f9-6580-416a-abd2-a978c3c5ae7f" />

| Model   | Video | F1   | mAP   |
|---------|-------|------|-------|
| YOLOv4  | B     | 0.79 | 0.82  |
| YOLOv4  | T     | 0.78 | 0.70  |
| YOLOX   | B     | 0.80 | 0.88  |
| YOLOX   | T     | 0.70 | 0.54  |

### Tracking
![tracker-gif_shortened](https://github.com/user-attachments/assets/e3c7976d-c3c1-4200-a764-6fb6cd415960)

<img width="2329" height="776" alt="tracker_res" src="https://github.com/user-attachments/assets/8a24453e-8661-4e3b-832d-8a4b5ce933d0" />

| Video | IDF1 | MOTA | MOTP |
|-------|------|------|------|
| B     | 0.79 | 0.86 | 0.80 |
| T     | 0.74 | 0.74 | 0.70 |

- Tracking quality **directly depends on detection reliability**.
- Better detection → more consistent track IDs → better lineage reconstruction.

---

## 💡 Key Insights

- DIC microscopy poses **unique challenges** compared to fluorescence imaging; segmentation methods often fail.
- Object detection + tracking is a **viable alternative** to traditional segmentation-heavy pipelines.
- **YOLOv4 + DeepSORT** is a strong combination for biological data where **cell morphology is highly variable**.
- Class imbalance (interphasic ≫ mitotic) must be addressed carefully through augmentation and evaluation strategies.

---

## 🚀 Future Directions

- Test scalability on **larger annotated datasets**.
- Extend to other **cell lines and imaging modalities**.
- Investigate **self-supervised or few-shot learning approaches** to reduce reliance on manual annotation.
- Explore **3D lineages** from z-stacks or confocal light-sheet microscopy.

---

## 🙌 Acknowledgments

This work is dedicated to supporting **biological research into cancer and novel therapeutics** by providing robust AI tools for microscopy.  
We thank the developers of **YOLO, YOLOX, DeepSORT**, and **Ilastik** for their contributions to open science.

---

## 📂 Repository Structure

Since this repo focuses more on the **framework and results** than the full codebase, the uploaded materials include:

---
