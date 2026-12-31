<h1 align="center">Ameena Naik</h1>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/amy666naik/amy666naik/main/assets/typing-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/amy666naik/amy666naik/main/assets/typing-light.svg">
    <img src="https://raw.githubusercontent.com/amy666naik/amy666naik/main/assets/typing-light.svg" width="600" alt="Building AI tools people can try · Catching changed bills with UPI · AI reads, tested code decides · Making vision-language models cheaper · Testing until the numbers hold up">
  </picture>
</p>

<p align="center">
  <b>Applied AI and machine learning</b> · Final-year AI &amp; Data Science student, graduating in 2027 · First author of an IEEE conference paper
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ameena-naik-a72580287"><img src="https://img.shields.io/badge/LinkedIn-Ameena%20Naik-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:ameenanaik24@gmail.com"><img src="https://img.shields.io/badge/Email-ameenanaik24%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center">
  <a href="#projects">Projects</a> ·
  <a href="#lets-connect">Let's connect</a> ·
  <a href="#how-they-work">How they work</a> ·
  <a href="#publication">Publication</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#beyond-code">Beyond code</a>
</p>

---

I take AI tools from a real problem to something people can try, and I measure whether they deserve to be trusted. Two of them run in your browser right now, with nothing to install.

## Projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://amy666naik.github.io/sahislip/"><img src="https://raw.githubusercontent.com/amy666naik/amy666naik/main/assets/sahislip.png" width="100%" alt="SahiSlip: change the bill, UPI will tell on you. A bill with a swapped item, what UPI paid, and the answer: don't pay this yet."></a>

**SahiSlip** catches a bill that was changed after it was paid, because the bill is sealed inside its own UPI payment. In the test it caught all 150 changed bills. Without the seal, the same checks caught 76.

**[Try to fool it](https://amy666naik.github.io/sahislip/)** · [Code](https://github.com/amy666naik/sahislip) · [![tests](https://github.com/amy666naik/sahislip/actions/workflows/ci.yml/badge.svg)](https://github.com/amy666naik/sahislip/actions/workflows/ci.yml)

<sub>Python, FastAPI, SQL, React, TypeScript, ONNX</sub>

</td>
<td width="50%" valign="top">

<a href="https://amy666naik.github.io/arzquote/"><img src="https://raw.githubusercontent.com/amy666naik/amy666naik/main/assets/arzquote.png" width="100%" alt="ArzQuote: messy message in, checked price out. A Hinglish message on the left, the quotation made from it on the right."></a>

**ArzQuote** turns a customer's messy message, in English, Arabic, Hinglish or Urdu, into a price quote. AI reads, tested code sets the price, and a person approves. On 36 messy messages simple rules got 5 right, and Gemini 3.8 Flash all 36.

**[Give it a message](https://amy666naik.github.io/arzquote/)** · [Code](https://github.com/amy666naik/arzquote) · [![tests](https://github.com/amy666naik/arzquote/actions/workflows/ci.yml/badge.svg)](https://github.com/amy666naik/arzquote/actions/workflows/ci.yml)

<sub>Python, Gemini, FastAPI, SQL, Streamlit, MCP</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/amy666naik/FishMeasure"><img src="https://raw.githubusercontent.com/amy666naik/amy666naik/main/assets/fishmeasure.jpg" width="100%" alt="FishMeasure: how long is that fish? Two fish on a printed board, measured at 35.1 and 27.8 centimetres."></a>

**FishMeasure** names a fish and measures it from a photo, even one taken from an angle. On 300 photos it had never seen, it got 99.6% of the species right and was 1.11 cm off on average.

**[Code](https://github.com/amy666naik/FishMeasure)** · [Train it in Colab](https://colab.research.google.com/github/amy666naik/FishMeasure/blob/main/notebooks/FishMeasure_Colab.ipynb) · [![tests](https://github.com/amy666naik/FishMeasure/actions/workflows/ci.yml/badge.svg)](https://github.com/amy666naik/FishMeasure/actions/workflows/ci.yml)

<sub>PyTorch, YOLO11, OpenCV</sub>

</td>
<td width="50%" valign="top">

<a href="#publication"><img src="https://raw.githubusercontent.com/amy666naik/amy666naik/main/assets/ue-clip.png" width="100%" alt="UE-CLIP: it only asks about what's there. A labelled street, and thirty words of which only the seven that are in the picture are lit up."></a>

**UE-CLIP** labels every pixel of an image, but first works out what is likely to be in it. That takes 4.3× less cross-attention compute, at 51.89% mIoU on ADE20K. First-author paper at ICon INDIA 2026, in press at IEEE.

**[The idea in one minute](#publication)**

<sub>PyTorch, CLIP, ViT-Adapter</sub>

</td>
</tr>
</table>

Also: [Smart Blind Stick](https://github.com/amy666naik/smart-blind-stick) (team), an AI mobility aid for visually impaired users, where I built the safety and emergency module ([PR #8](https://github.com/gee-46/smart-blind-stick/pull/8)), and [AeroSense](https://github.com/amy666naik/AeroSense) (team), acoustic fault detection for UAV propellers.

## Let's connect

- **Break something.** Get a changed bill past [SahiSlip](https://amy666naik.github.io/sahislip/), or send [ArzQuote](https://amy666naik.github.io/arzquote/) a message it can't read. Then tell me how you did it ([SahiSlip](https://github.com/amy666naik/sahislip/issues/new?template=wrong-answer.yml), [ArzQuote](https://github.com/amy666naik/arzquote/issues/new?template=misread.yml)).
- **Build something with me.** These are a good size for a first pull request: [another Indian language](https://github.com/amy666naik/sahislip/issues/3), [a company from a trade you know](https://github.com/amy666naik/arzquote/issues/2), [more fish species](https://github.com/amy666naik/FishMeasure/issues/2).
- **Spare one rupee.** Pay it by UPI and [tell me what your app did with the note](https://github.com/amy666naik/sahislip/issues/1). That is the one thing I can't test from my desk.
- **Work or research?** I'm open to applied AI roles and research collaborations. Write to me on [LinkedIn](https://www.linkedin.com/in/ameena-naik-a72580287) or by [email](mailto:ameenanaik24@gmail.com).

## How I work

- **Start from the problem.** Anyone can edit a bill on a phone, but nobody can edit a payment. SahiSlip is built on that.
- **Let AI read and tested code decide.** In ArzQuote the model never sees a price, so it can't invent one.
- **Measure before claiming.** I score a model on data kept aside, next to a simple baseline, and write down what it gets wrong.
- **Ship it tested.** SahiSlip, ArzQuote and FishMeasure run their tests on every push.

## How they work

<sub>Click a project to open it.</sub>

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
- The demo has no server and no AI model. The same app runs inside the page, with the simple rules, so it is easy to catch out.

</details>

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
- Evaluated with leakage-safe splits by fish group and cluster-bootstrap confidence intervals; 71 tests run on every push.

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
- The alert for guardians carries a Google Maps link and every incident is logged. Sending the alert is simulated for now. 12 automated tests cover the flow.

</details>

---

## Publication

**Entropy-Guided Adaptive Prompt Sparsification for Efficient Open-Vocabulary Semantic Segmentation**<br>
First author · ICon INDIA 2026 · IEEE Xplore (in press)

<details>
<summary><b>The idea in one minute</b></summary>
<br>

Open-vocabulary segmentation models label every pixel by comparing the image with a text prompt for every class, even classes that clearly aren't in the picture. UE-CLIP first asks *which classes are likely here?* and only keeps those prompts. On ADE20K that means about 7 prompts instead of 30, 4.3× less cross-attention compute and 46.9 FPS, with accuracy slightly above the baseline (51.89% vs 51.46% mIoU).

</details>

---

## Tech stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=flat-square&logo=sqlite&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

**AI and machine learning**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini%20API-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/Ultralytics%20YOLO-111F68?style=flat-square)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)

**Backend, testing and tools**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)

**Evaluation:** held-out tests, simple baselines, error analysis, F1, ROC-AUC, mIoU, bootstrap confidence intervals

**Certificate:** Introduction to Large Language Models (NPTEL)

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

- I enjoy the part where technology meets people: understanding the problem, building the solution and explaining it clearly. It helps that I'm a good speaker, and have won multiple debates and speech competitions.
- I grew up in Jeddah, Saudi Arabia, by the Red Sea, which is where my interest in fisheries monitoring (and FishMeasure) comes from.
- I speak English, Hindi, Arabic, Urdu, Marathi and Kannada.

</details>

<details>
<summary><b>Ask me about</b></summary>
<br>

Catching changed bills without accusing honest people · testing language models fairly · efficient segmentation · measuring things from photos · turning a model into something people can use

</details>

---

<p align="center"><i>Open to applied AI roles and research collaborations.</i><br>
<a href="mailto:ameenanaik24@gmail.com">Say hello</a> · <a href="#top">Back to top ↑</a></p>
