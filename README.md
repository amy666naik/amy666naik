# Ameena Naik

India · [ameenanaik24@gmail.com](mailto:ameenanaik24@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ameena-naik-a72580287)

*Computer Vision Research · Species ID & Measurement from Images · AI for Environmental Monitoring*

---

## Summary

Final-year AI and Data Science undergraduate (graduating May 2027) and co-author of an IEEE Xplore 2026 paper on open-vocabulary semantic segmentation with CLIP. I build and rigorously evaluate vision models for real-world images, and want to apply them to coral reef fisheries monitoring, where reliable species ID and sizing from catch photos supports sustainable, food-secure fisheries.

## Education

**B.E. Artificial Intelligence and Data Science**, S. G. Balekundri Institute of Technology (SGBIT), India — CGPA 8.0/10, expected May 2027

## Publication

**Entropy-Guided Adaptive Prompt Sparsification for Efficient Open-Vocabulary Semantic Segmentation**
Co-author · ICon INDIA 2026 · IEEE Xplore (in press)

- Proposed UE-CLIP: a frozen CLIP ViT-L/14-336 backbone with multi-label class prediction that keeps only likely class prompts, plus a ViT-Adapter and UPerNet decoder.
- On ADE20K (150 classes), reached 51.89% mIoU, ahead of CLIP-SP (51.46%), while cutting the average prompt budget from 30 to 7 (−76.7%).
- Cut cross-attention compute 4.3× and ran at 46.9 FPS; built the full training, inference and benchmarking pipeline in PyTorch.

## Projects

### [FishMeasure](https://github.com/amy666naik/FishMeasure) — Fish Species ID and Length Measurement from Catch Photos

- Built an open-source pipeline: YOLO11 segmentation, a species classifier, ArUco-board perspective correction and skeleton-midline length, with leakage-safe splits and 65 automated tests.
- On held-out AutoFish groups (3,759 fish): 99.3% of fish found, mask mAP50-95 93.6, 99.6% species accuracy; length error 1.7% on separated fish, 3.6% (MAE 1.11 cm) on all fish after a learned correction.
- Ran an image-settings experiment on real AutoFish photos (9 conditions × 4 levels): perspective correction kept length error at 5.5% at a 40° tilt vs 27.5% without it; motion blur, not exposure or glare, was the main failure. Wrote a field-pilot protocol from the results.

### [Smart Blind Stick](https://github.com/amy666naik/smart-blind-stick) — AI-Powered Assistive Mobility System · Team project

- Team-built smart cane for visually impaired users: YOLOv8n object detection, sensors, GPS, ESP32 firmware and an Android companion app.
- Built the safety and emergency module: fall detection with a cancel countdown to cut false alarms, manual SOS, an emergency state machine and guardian alerts with map links (12 automated tests; [pull request #8](https://github.com/gee-46/smart-blind-stick/pull/8)).

### [AeroSense](https://github.com/amy666naik/AeroSense) — Acoustic Fault and Anomaly Detection for UAV Propellers

- Trained a compact CNN (106K parameters) on 64-band log-Mel spectrograms from the TII UAV Propeller Anomaly Audio Dataset (293 recordings, 18,569 segments): 96.0% test accuracy and 0.961 macro F1 across 4 damage-severity classes.
- Added a convolutional autoencoder trained only on normal audio to flag faults the classifier never saw: F1 0.928, ROC-AUC 0.909.
- Split data by recording to prevent leakage, fitted the anomaly threshold on validation data only, and explained predictions with Grad-CAM; served models through FastAPI with 75 passing automated tests.

## Skills

- **Computer vision and audio:** PyTorch, OpenCV, CLIP, YOLO11, semantic and instance segmentation, ArUco camera calibration, autoencoders, Librosa, Grad-CAM
- **Evaluation:** mIoU, accuracy/F1, ROC-AUC, error analysis, leakage-safe splits, baselines, speed benchmarks
- **Statistics:** mixed-effects models, bootstrap confidence intervals, Bland–Altman, cluster-robust regression
- **Programming and tools:** Python, C/C++, Java, NumPy, SciPy, Pandas, scikit-learn, FastAPI, Pytest, Git

## Certifications

Introduction to Large Language Models (NPTEL) · IELTS: 7.5
