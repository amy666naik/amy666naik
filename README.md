<h1 align="center">Ameena Naik</h1>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/amy666naik/amy666naik/main/assets/typing-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/amy666naik/amy666naik/main/assets/typing-light.svg">
    <img src="https://raw.githubusercontent.com/amy666naik/amy666naik/main/assets/typing-light.svg" width="600" alt="Building computer vision systems · Efficient open-vocabulary segmentation · Measuring objects from photos · Safety features for assistive devices · Testing models until the numbers hold up">
  </picture>
</p>

<p align="center">
  <b>Computer vision and machine learning</b> · Final-year AI &amp; Data Science student · IEEE Xplore author
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ameena-naik-a72580287"><img src="https://img.shields.io/badge/LinkedIn-Ameena%20Naik-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:ameenanaik24@gmail.com"><img src="https://img.shields.io/badge/Email-ameenanaik24%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center">
  <a href="#projects">Projects</a> ·
  <a href="#how-they-work">How they work</a> ·
  <a href="#publication">Publication</a> ·
  <a href="#journey">Journey</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#beyond-code">Beyond code</a>
</p>

---

I build and evaluate machine learning systems, mostly in computer vision, and I test them carefully enough to trust the numbers they give. My work so far spans efficient open-vocabulary segmentation, measuring objects from photos, sealing shop bills so that nobody can change them, an AI assistant that drafts price quotes, and safety features for an assistive device.

```yaml
name: Ameena Naik
focus: [computer vision, efficient deep learning, model evaluation]
research: UE-CLIP, efficient open-vocabulary segmentation (ICon INDIA 2026, IEEE Xplore)
education: B.E. AI & Data Science, S. G. Balekundri Institute of Technology (2027)
spoken: [English, Hindi, Arabic, Urdu, Marathi, Kannada]
```

**How I work**

- **Measure before claiming.** Leakage-safe splits, confidence intervals and error analysis, so a reported number holds up on new data.
- **Make it fast enough to use.** UE-CLIP cuts inference cost by 4.3× without losing accuracy.
- **Ship it tested.** Scripted pipelines with automated tests: FishMeasure runs 65 tests in CI on every push.

---

## Projects

| Project | Highlights | Stack |
|:--|:--|:--|
| **UE-CLIP** (paper)<br>Efficient open-vocabulary semantic segmentation | 51.89% mIoU on ADE20K · prompt budget cut from 30 to 7 · 4.3× less cross-attention compute | PyTorch, CLIP, ViT-Adapter |
| **[SahiSlip](https://github.com/amy666naik/sahislip)**<br>Seals a shop's bill inside its UPI payment, so a change made later shows · [try to fool it](https://amy666naik.github.io/sahislip/)<br>[![tests](https://github.com/amy666naik/sahislip/actions/workflows/ci.yml/badge.svg)](https://github.com/amy666naik/sahislip/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/license-MIT-blue) | 300 made-up bills: caught all 150 that were changed after paying, against 76 without the seal, and stopped 5 of 150 honest ones · explains itself in English, Hindi, Marathi, Kannada and Urdu · the whole app, Python included, runs in the browser | Python, FastAPI, SQLite, React, TypeScript, ONNX |
| **[ArzQuote](https://github.com/amy666naik/arzquote)**<br>AI assistant that turns messy customer messages in three languages into checked quotes<br>[![tests](https://github.com/amy666naik/arzquote/actions/workflows/ci.yml/badge.svg)](https://github.com/amy666naik/arzquote/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/license-MIT-blue) | 36 messy sample messages: simple rules got 5 right, Gemini 3.8 Flash all 36 · the AI never sets a price · a person approves every quote | Python, Gemini, FastAPI, Streamlit |
| **[FishMeasure](https://github.com/amy666naik/FishMeasure)**<br>Fish species ID and length measurement from catch photos<br>[![tests](https://github.com/amy666naik/FishMeasure/actions/workflows/ci.yml/badge.svg)](https://github.com/amy666naik/FishMeasure/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/license-MIT-blue) | 99.6% species accuracy · 1.11 cm mean length error · perspective correction for tilted photos | PyTorch, YOLO11, OpenCV |
| **[Smart Blind Stick](https://github.com/amy666naik/smart-blind-stick)** (team)<br>AI mobility aid for visually impaired users | Built the safety and emergency module: fall detection, manual SOS and guardian alerts ([PR #8](https://github.com/gee-46/smart-blind-stick/pull/8)) | FastAPI, SQLAlchemy, pytest |

Also: [AeroSense](https://github.com/amy666naik/AeroSense) (team), acoustic fault detection for UAV propellers (PyTorch, Librosa)

### How they work

<sub>Click a project to open it.</sub>

<details>
<summary><b>UE-CLIP</b> · keeps only the prompts an image needs</summary>
<br>

```mermaid
flowchart TB
    A[Image →<br/>frozen CLIP<br/>ViT-L/14-336] --> B[Multi-label<br/>class prediction<br/>+ dynamic<br/>prompt selection]
    B -->|about 7 of 30 prompts| C[ViT-Adapter<br/>+ UPerNet]
    A --> C
    C --> D[Segmentation<br/>map]
```

- A lightweight multi-label classifier predicts which classes are likely in the image, and only those class prompts go on to segmentation: 7 on average instead of 30.
- Fewer prompts means 4.3× less cross-attention compute and 46.9 FPS, at 51.89% mIoU on ADE20K (150 classes), ahead of CLIP-SP (51.46%).
- I built the full training, inference and benchmarking pipeline in PyTorch.

</details>

<details>
<summary><b>SahiSlip</b> · change an item on a bill, and the UPI payment gives you away</summary>
<br>

```mermaid
flowchart TB
    A[Shop makes a bill] --> B[Everything on it becomes<br/>a seal of 16 letters]
    B --> C[(Note of the<br/>UPI payment)]
    A --> D[Staff send in<br/>a photo of the bill]
    D --> E[The print and its<br/>QR code are read]
    E --> F[Do the print, the code<br/>and the payment agree?]
    C --> F
    F --> G[An answer, with the<br/>evidence circled]
    G --> H[Finance decides]
```

- Swap "earphones" for "printer cartridge" at the same price, and the total still fits the payment. The seal doesn't. The shop needs no new machine and signs up with nobody, because the bank already keeps the note.
- No shop seals its bills yet, so I tested it on 300 made-up ones, photographed by a program. It caught all 150 that were changed after paying, and stopped 5 of 150 honest ones, all of them bad photos. Without the seal, the other checks caught 76.
- Most bills have no seal. On 218 real receipts kept aside for testing, the other checks caught 30 of the 35 that volunteers had altered and stopped 20 of 183 genuine ones. The payments behind them were simulated.
- I also asked Gemini directly whether 120 real receipts were altered. It wrongly accused 23 of 101 genuine ones. With Gemini only reading the figures, and the checks deciding with the payment and the picture to go on, that fell to 4.
- The demo has no server. The same FastAPI service runs inside the page, with its database and both networks, so nothing you try is uploaded.

</details>

<details>
<summary><b>ArzQuote</b> · from a messy message to a checked quote</summary>
<br>

```mermaid
flowchart TB
    A[Customer message<br/>English, Arabic,<br/>Hindi or Urdu] --> B[Language model<br/>reads what<br/>was asked]
    B --> C[Checks against<br/>the message]
    C --> D[Tested code<br/>works out prices]
    D --> E[Reply drafted in<br/>their language]
    E --> F[A person<br/>approves it]
```

- The model only reads the message. It never sees or writes a price, so it can't invent one.
- A second company, in another country and industry, was added with three data files and no code changes.
- Scored on 84 made-up messages kept aside for testing. On the 36 messy ones, simple rules got 5 fully right, Gemini 3.5 Flash-Lite 30 and Gemini 3.8 Flash all 36.

</details>

<details>
<summary><b>FishMeasure</b> · from a catch photo to species and length</summary>
<br>

```mermaid
flowchart TB
    A[Catch photo<br/>on a printed board] --> B[ArUco markers<br/>to homography]
    A --> C[YOLO11-seg<br/>finds each fish]
    C --> D[Species<br/>classifier]
    C --> E[Midline length<br/>in cm]
    B --> E
    D --> F[Per-fish table<br/>and catch indicators]
    E --> F
```

- One class-agnostic YOLO11 model finds every fish and a separate classifier names the species, so adding new species means retraining only the classifier.
- Length is measured in centimetres on the board plane, along a midline that follows bent fish. The board also corrects camera tilt: 5.5% error at 40° instead of 27.5%.
- Evaluated with leakage-safe splits by fish group and cluster-bootstrap confidence intervals; 65 tests run on every push.

</details>

<details>
<summary><b>Smart Blind Stick</b> · the emergency module I built</summary>
<br>

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> PENDING_CONFIRMATION: fall detected
    IDLE --> ACTIVE_SOS: SOS button
    PENDING_CONFIRMATION --> CANCELLED: cancelled in 20 s
    PENDING_CONFIRMATION --> ACTIVE_SOS: no reply in 20 s
    ACTIVE_SOS --> RESOLVED: guardian resolves
    CANCELLED --> IDLE
    RESOLVED --> IDLE
```

- Fall detection combines four signals into a confidence score: free fall (below 0.6 g), an impact spike (above 2.4 g), a tilt past 40° and 2.5 s of stillness.
- A 20-second window lets the user cancel a false alarm; if there is no response, the stick escalates to SOS on its own.
- Guardians get an alert with a Google Maps link, every incident is logged, and 12 automated tests cover the flow.

</details>

---

## Publication

**Entropy-Guided Adaptive Prompt Sparsification for Efficient Open-Vocabulary Semantic Segmentation**<br>
Author · ICon INDIA 2026 · IEEE Xplore (in press)

<details>
<summary><b>The idea in one minute</b></summary>
<br>

Open-vocabulary segmentation models label every pixel by comparing the image with a text prompt for every class, even classes that clearly aren't in the picture. UE-CLIP first asks *which classes are likely here?* and only keeps those prompts. On ADE20K that means about 7 prompts instead of 30, 4.3× less cross-attention compute and 46.9 FPS, with accuracy slightly above the baseline (51.89% vs 51.46% mIoU).

</details>

---

## Journey

<details>
<summary><b>Click to see the timeline</b></summary>
<br>

```mermaid
timeline
    2023 : Started B.E. in AI and Data Science
    2026 : UE-CLIP paper at ICon INDIA (IEEE Xplore)
         : Built FishMeasure
         : Safety module for the Smart Blind Stick
         : Built ArzQuote and SahiSlip
    2027 : Graduating
```

</details>

---

## Tech stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

**Machine learning and computer vision**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/Ultralytics%20YOLO-111F68?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)

**Backend, testing and tools**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)

**Evaluation and statistics:** mIoU, F1, ROC-AUC, leakage-safe splits, error analysis, mixed-effects models, bootstrap confidence intervals, Bland–Altman analysis

---

## Certification

Introduction to Large Language Models (NPTEL)

<!-- Contribution snake: hidden until the contribution graph fills up. To show it, delete this line and the closing line below.
## GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/amy666naik/amy666naik/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/amy666naik/amy666naik/output/github-snake.svg">
  <img src="https://raw.githubusercontent.com/amy666naik/amy666naik/output/github-snake.svg" alt="A snake eating Ameena's GitHub contribution graph, redrawn every day">
</picture>
-->

---

## Beyond code

<details>
<summary><b>A bit more about me</b></summary>
<br>

- Grew up in Jeddah, Saudi Arabia, by the Red Sea, which is where my interest in fisheries monitoring (and FishMeasure) comes from.
- I enjoy the part where technology meets people: understanding the problem, building the solution and explaining it clearly.

</details>

<details>
<summary><b>Ask me about</b></summary>
<br>

Efficient segmentation · measuring things from photos · evaluating models honestly · AI for fisheries and the ocean · turning a model into something people can use

</details>

---

<p align="center"><i>Open to research collaborations in computer vision and machine learning.</i><br>
<a href="mailto:ameenanaik24@gmail.com">Say hello</a> · <a href="#top">Back to top ↑</a></p>
