# Ameena Naik

**Final-year B.E. student in Artificial Intelligence and Data Science** at S. G. Balekundri Institute of Technology, India (graduating May 2027).

I work on computer vision for real-world measurement: finding, identifying and measuring objects in photos, and testing models carefully enough to trust the numbers they give. Right now I am taking fish measurement from benchmark data towards real field photos.

[LinkedIn](https://www.linkedin.com/in/ameena-naik-a72580287) · Open to research internships in computer vision and environmental monitoring

---

## Featured project

### [FishMeasure](https://github.com/amy666naik/FishMeasure): fish species ID and length measurement from catch photos

An open-source pipeline that finds every fish in a catch photo, identifies its species and measures its length, then turns those lengths into fisheries indicators such as the share of mature fish.

- **Pipeline:** YOLO11 instance segmentation, a species classifier, ArUco-board perspective correction, skeleton-midline length and a learned length correction.
- **Held-out AutoFish groups (3,759 fish):** 99.3% of fish found, mask mAP50-95 93.6, 99.6% species accuracy, length error 1.7% on separated fish and 3.6% overall (MAE 1.11 cm).
- **Real-photo stress test:** at a 40° camera tilt, perspective correction kept length error at 5.5% versus 27.5% without it. Motion blur, not lighting, was the main failure.
- **Reproducible:** leakage-safe splits, automated tests and CI, plus a field-pilot protocol written from the results.

`PyTorch` `Ultralytics YOLO11` `OpenCV` `NumPy` `pandas` `pytest`

---

## Publication

**Entropy-Guided Adaptive Prompt Sparsification for Efficient Open-Vocabulary Semantic Segmentation**
Co-author · ICon INDIA 2026 · IEEE Xplore (in press)

UE-CLIP keeps only the class prompts likely to appear in an image. On ADE20K (150 classes) it reached 51.89% mIoU while cutting the average prompt budget from 30 to 7, with 4.3× less cross-attention compute and 46.9 FPS.

---

## Team projects

- **[Smart Blind Stick](https://github.com/gee-46/smart-blind-stick):** an AI-powered mobility aid for visually impaired users, combining YOLOv8n object detection, sensors, GPS and a companion app.
  **My part:** the safety and emergency module, with fall detection and a cancel countdown to cut false alarms, manual SOS, an emergency state machine and guardian alerts with map links ([pull request #8](https://github.com/gee-46/smart-blind-stick/pull/8)).
- **[MannMitra](https://genai-project-nu-five.vercel.app/):** a generative-AI mental-wellness companion for students, built with a teammate on Google Cloud. I worked on the conversational flows and mood tracking.

---

## Skills

- **Computer vision and ML:** PyTorch, OpenCV, YOLO11, CLIP, semantic and instance segmentation, ArUco camera calibration
- **Evaluation and statistics:** mIoU, F1, ROC-AUC, error analysis, leakage-safe splits, mixed-effects models, bootstrap confidence intervals, Bland–Altman analysis
- **Tools:** Python, NumPy, pandas, scikit-learn, FastAPI, pytest, Git, GitHub Actions, Google Colab
