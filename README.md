 # Comparative Evaluation of YOLOv8n and YOLOv9t for Organic and Inorganic Waste Detection

This repository provides experiment code, run artifacts, configuration details, split records, and evaluation summaries for comparing **YOLOv8n** and **YOLOv9t** on organic and inorganic waste detection.

## Experiment Overview
- **Framework:** Ultralytics YOLO (`v8.4.227`) in Python / Google Colab
- **Hardware:** NVIDIA Tesla T4 GPU (14,913 MiB) for training; CPU evaluation for inference latency
- **Dataset:** Public Roboflow Universe dataset (`Deteksi-Sampah-Organik-Anorganik` v3)
  - MD5 integrity audit: 5,635 unique images, 1,254 identical duplicates, 0 cross-split data leakage, 0 corrupted test images
  - Test set: 314 images (336 instances, 1 background image) across `Sampah Organik` (152 images / 152 instances), `Sampah Anorganik` (135 images / 155 instances), and `Sampah-Anorganik` (26 images / 29 instances)
- **Training Configuration (50 epochs):**
  - Image size (`imgsz`): `640`
  - Batch size: `16`
  - Optimizer / initial learning rate (`lr0`): `auto` / `0.01`
  - Random seed: `42` (single-seed run)

## Repository Structure
- `eksperimen_ke_2.py` — Main experiment script for training and evaluation
- `yolov8n_50ep/` — Saved training and evaluation outputs/artifacts for YOLOv8n (50 epochs)
- `yolov9t_50ep/` — Saved training and evaluation outputs/artifacts for YOLOv9t (50 epochs)
- `configs/` — Dataset and hyperparameter configuration files (e.g., `data.yaml`)
- `splits/` — Split file lists (`train_images.txt`, `val_images.txt`, `test_images.txt`) and `md5_audit_summary.json`
- `.gitignore` — Git ignore rules for temporary and cache files

> **Note:** Raw image files and oversized checkpoints are not duplicated in full in this repository; please refer to the original Roboflow Universe dataset source for raw images. Multi-seed runs (≥ 3–5 seeds), physical edge-device benchmarks, and newer detectors (such as YOLO11 or RT-DETR) remain outside the current scope and are documented as future work.
