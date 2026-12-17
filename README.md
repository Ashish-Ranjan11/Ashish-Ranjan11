<div align="center">

<img src="assets/hero.svg" width="100%" alt="Ashish Ranjan: B.Tech CSE (AI & ML) at SMIT '28, ex-SWE intern at C-DAC (MeitY)" />

</div>

<br/>

<img src="assets/work-tree.svg" width="100%" alt="tree ~/work: forensics, healthcare, research and products" />

<br/>

## `01` &nbsp;experience/ &nbsp;<sub>· C-DAC, Centre in NorthEast (MeitY)</sub>

<p align="center">
<img src="assets/cdac.svg" width="49%" alt="C-DAC experience card"/>
<a href="https://github.com/Ashish-Ranjan11/F.O.R.G.E"><img src="assets/forge.svg" width="49%" alt="F.O.R.G.E. card"/></a>
</p>

<details>
<summary><b>▸ what I built there</b></summary>
<br/>

**AI R&D / SWE Intern** · IIT Guwahati Research Park · May – Jul 2026

- Built **F.O.R.G.E.**, an explainable multimodal forensics pipeline for India's **National Cyber Crime Reporting Portal (NCRP)**. It reached **95%+ accuracy on a 60K+ cross-dataset** spanning text, image and audio.
- Designed FastAPI inference microservices with OCR/PDF ingestion, **SHA-256 evidence-integrity checks** and Docker workflows
- Added SHAP and Grad-CAM explanations so investigators can audit every verdict

```mermaid
flowchart LR
  T[Text] --> S[Transformer · TF-IDF · N-gram · SBERT] --> X1[sentence-level SHAP]
  I[Image] --> E[EfficientNet + RF] --> X2[Grad-CAM]
  A[Audio] --> L[LFCC/MFCC → CNN-BiLSTM] --> X3[acoustic evidence]
  V[Video] --> R[RetinaFace + temporal checks] --> X4[evidence hashing]
  X1 & X2 & X3 & X4 --> P[Forensic report]
```

</details>

## `02` &nbsp;healthcare/ &nbsp;<sub>· from clinics to field workers</sub>

<p align="center">
<a href="https://github.com/Ashish-Ranjan11/ANEYE"><img src="assets/netraai.svg" width="49%" alt="ANEYE x NetraAI card"/></a>
<a href="https://github.com/Ashish-Ranjan11/ASHACONNECT"><img src="assets/ashaconnect.svg" width="49%" alt="ASHACONNECT card"/></a>
</p>

<details>
<summary><b>▸ results & details</b></summary>
<br/>

**ANEYE × NetraAI** · SIH 2026 · [live](https://netraai-two.vercel.app) · [demo video](https://youtu.be/jr4Tkohdplc)

| metric | value |
|---|---:|
| ICDR 5-class accuracy | **83.77%** |
| referable-DR sensitivity | **95.97%** |
| IDRiD lesion segmentation (macro Dice) | **0.5699** |
| ANEYE multi-disease accuracy (40K+ fundus images) | **90%+** |

- Five-stage pipeline: quality gate → ICDR grading → lesion segmentation → Grad-CAM → TRACE-DR, which decides between recapture, review and referral
- Modelled **100,000 rural screenings a year across 147 scenarios** in MATLAB, Simulink and SimEvents

**ASHACONNECT**
- A Gemini-powered live voice agent that lets ASHA workers run field-care workflows by talking
- Beneficiary registration, maternal health, immunization tracking, appointments and SOS alerts in one place
- Role-based access with audit logs, automated reminders, and PDF reports for families and PHCs

</details>

## `03` &nbsp;research/ &nbsp;<sub>· measured against baselines on held-out data</sub>

<p align="center">
<a href="https://github.com/Ashish-Ranjan11/ATLAS-NeuralTerrain"><img src="assets/atlas.svg" width="49%" alt="ATLAS card"/></a>
<a href="https://github.com/Ashish-Ranjan11/PULSE"><img src="assets/pulse.svg" width="49%" alt="PULSE card"/></a>
</p>

<details>
<summary><b>▸ results</b></summary>
<br/>

**ATLAS**: mean RMSE (TECU) across four held-out GNSS dates

| observations | Kriging | calibrated Kriging | **trend + residual** |
|---:|---:|---:|---:|
| 500 | 3.077 | 2.845 | **2.626** |
| 3,500 | 2.913 | 2.695 | **2.430** |

**PULSE**: 30 s UDP bot run with combined network impairments

| | fixed 60 Hz | **PULSE-Risk** |
|---|---:|---:|
| mean AoI | 156 ms | **93 ms** |
| P95 AoI | 932 ms | **294 ms** |
| bandwidth | 136 kbps | **68 kbps** |
| queue drops | 49 | **0** |

</details>

## `04` &nbsp;products/ &nbsp;<sub>· shipped and deployed</sub>

<p align="center">
<a href="https://github.com/Ashish-Ranjan11/WEMATCH"><img src="assets/wematch.svg" width="49%" alt="WEMATCH card"/></a>
<a href="https://github.com/Ashish-Ranjan11/Digi_Darshan"><img src="assets/digi-darshan.svg" width="49%" alt="Digi-Darshan card"/></a>
</p>

<details>
<summary><b>▸ details</b></summary>
<br/>

**WEMATCH** · [live demo](https://wematch-3cpm.onrender.com) · [case study](https://wematch-3cpm.onrender.com/case-study)
- Turns preferences a candidate states in chat into approved, versioned policies, then decides which jobs to send, verify, exclude or suppress, and explains why

**Digi-Darshan**
- Forecasts crowd inflow, monitors density live over WebSockets, and manages visitor slots for pilgrimage sites

</details>

## `05` &nbsp;stack/

<img src="assets/stack-tree.svg" width="100%" alt="Tech stack tree: Python, C++, JavaScript, TypeScript, PyTorch, TensorFlow, Transformers, scikit-learn, OpenCV, YOLO, LangChain, LangGraph, Gemini, FastAPI, Flask, Node.js, WebSockets, JWT, React, Next.js, Tailwind, Figma, PostgreSQL, MongoDB, SQLite, SQLAlchemy, Pandas, NumPy, Docker, Git, Linux, Colab, Kaggle" />

## `~` &nbsp;contact/

<img src="assets/contact.svg" width="100%" alt="Contact: ashishranjan1109@gmail.com, linkedin.com/in/ashish-ranjan-77a422371, github.com/Ashish-Ranjan11" />

<p align="center">
<a href="mailto:ashishranjan1109@gmail.com"><img src="https://img.shields.io/badge/mail_me-161b22?style=for-the-badge&logo=gmail&logoColor=ffb454"/></a>
<a href="https://www.linkedin.com/in/ashish-ranjan-77a422371"><img src="https://img.shields.io/badge/connect_on_linkedin-161b22?style=for-the-badge&logo=linkedin&logoColor=ffb454"/></a>
</p>

<p align="center"><sub><code>$ exit</code> &nbsp;·&nbsp; thanks for scrolling. Open any card to see the code.</sub></p>
