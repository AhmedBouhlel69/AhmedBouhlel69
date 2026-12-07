<div align="center">

<img src="assets/banner.svg" alt="Ahmed Bouhlel: MLOps, Data, 5G/6G AIOps. Signal lab with spectrogram, I/Q constellation and network slices" width="100%"/>

<img src="assets/terminal.svg" alt="Boot log: deep learning, MLOps, 5G/6G AIOps, side quests in progress, seeking PFE 2027" width="100%"/>

<br/>

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-a--bouhlel-ff2a6d?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d0221)](https://linkedin.com/in/a-bouhlel)
[![Mail](https://img.shields.io/badge/MAIL-SEND_MESSAGE-05d9e8?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0d0221)](mailto:ahmed.bouhlel.2003@gmail.com)
[![Status](https://img.shields.io/badge/STATUS-OPEN_TO_PFE_2027-39ff14?style=for-the-badge&labelColor=0d0221)](#-press-start)

`▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄▀▄`

</div>

## 🕹️ PLAYER 1

```text
┌──────────────────────────────────────────────────────────────┐
│  PLAYER 1  Ahmed Bouhlel                                     │
│  CLASS     Software Engineering, Data track (ESPRIT, Tunis)  │
│  GUILD     IEEE Computer Society ESPRIT SB, Chair            │
│  QUEST     End-of-studies internship (PFE), 2027             │
│  LOADOUT   Python, PyTorch, MLflow, ONNX, Docker             │
│  ARENA     MLOps, data pipelines, 5G/6G network intelligence │
└──────────────────────────────────────────────────────────────┘
```

I build machine-learning systems that have to **keep working after the notebook**: tracked, served, monitored and explained. Most of my projects sit where data science meets telecom: network slicing, radio signals, SLA prediction, and a home router I monitor like a tiny 5G network.

---

## 🎮 SELECT YOUR CLASS

| CLASS | WHAT I DO WITH IT | SIGNATURE MOVES |
| :-- | :-- | :-- |
| **⚙️ MLOps Engineer** | Take models from experiment to monitored service | MLflow, FP16 ONNX, Docker, Jenkins, SonarQube, Prometheus, Grafana, Kibana |
| **📈 Data Scientist** | Forecasting, deep learning, honest evaluation | Quantile gradient boosting, BiLSTM, CNNs, SHAP, Grad-CAM, leakage-aware splits |
| **🔧 Data Engineer** | Pipelines you can audit and trust | ELT, scheduled syncs, data-quality checks, audit trails, PostgreSQL / SQL Server |
| **📡 Telecom AI** | Make networks measurable and predictable | 5G/6G slicing, SLA prediction, SINR / RSRP analysis, radio I/Q classification |

---

## 🔥 ACTIVE QUESTS (work in progress)

Two projects I have built a lot of, and have **not** called finished yet.

### QUEST 01: Universal File Converter & PDF Toolkit

> *Convert anything, upload nothing.* A local-first desktop app and CLI. No cloud, no accounts.

![Status](https://img.shields.io/badge/STATUS-IN_DEVELOPMENT-fff200?style=flat-square&labelColor=0d0221)
![Python](https://img.shields.io/badge/PYTHON-0d0221?style=flat-square&logo=python&logoColor=05d9e8)
![Qt](https://img.shields.io/badge/PYSIDE6_/_QML-0d0221?style=flat-square&logo=qt&logoColor=05d9e8)
![ONNX](https://img.shields.io/badge/ONNX-0d0221?style=flat-square&logo=onnx&logoColor=05d9e8)
![pytest](https://img.shields.io/badge/PYTEST-0d0221?style=flat-square&logo=pytest&logoColor=05d9e8)

- **One engine, many formats:** PDF, DOCX, XLSX, PPTX, ODT, RTF, CSV and images (HEIC, JPG, PNG, WEBP, TIFF and more), from a Qt Quick dark-mode GUI or a CLI.
- **Native PDF toolkit:** merge with bookmarks, split by range or burst, reorder and rotate pages, and compress with a guard so the output is never bigger than the source.
- **Privacy scrubber:** inspects and strips metadata (EXIF/GPS, PDF XMP, Office author history, RTF and HTML tags). Every run reports three lists: **Removed**, **Kept** and **Cannot check**, so it never claims more than it did.
- **Local background removal and OCR:** ONNX cutouts with paste-from-clipboard, plus Tesseract text extraction.
- **Hardened by design:** a single false-success gate (empty outputs count as failures), atomic writes that never overwrite by accident, and zip-bomb, path-traversal and magic-byte guards.
- **Ships as:** a PyInstaller `.exe`, backed by a broad pytest suite (QML UI, COM concurrency, security, metadata, CLI).

### QUEST 02: NetCheck

> *A local observatory for your internet connection and every device on your Wi-Fi.*

![Status](https://img.shields.io/badge/STATUS-IN_DEVELOPMENT-fff200?style=flat-square&labelColor=0d0221)
![Python](https://img.shields.io/badge/PYTHON-0d0221?style=flat-square&logo=python&logoColor=05d9e8)
![scikit-learn](https://img.shields.io/badge/SCIKIT--LEARN-0d0221?style=flat-square&logo=scikitlearn&logoColor=05d9e8)
![SQLite](https://img.shields.io/badge/SQLITE-0d0221?style=flat-square&logo=sqlite&logoColor=05d9e8)
![JavaScript](https://img.shields.io/badge/JAVASCRIPT-0d0221?style=flat-square&logo=javascript&logoColor=05d9e8)
![OpenWrt](https://img.shields.io/badge/OPENWRT-0d0221?style=flat-square&logo=openwrt&logoColor=05d9e8)

- **Per-device usage from the router:** reads the OpenWrt connection table to measure each device's traffic and what it talks to. Checked against the router's own counters (8 MB test download: 8.82 MB credited, 8.81 MB on the link).
- **5G NSA signal monitor:** SINR, RSRP and RSRQ for the 4G anchor and the 5G leg, with a **placement mode** to find the best spot for the router.
- **Reliability engine:** outage detection, uptime, and a weekly **SLA report card** with KPIs, grades and a PDF.
- **Explainable ML, all on your PC:** quantile gradient-boosting usage forecaster, IsolationForest latency anomalies, load-to-latency regression and KMeans device groups, with **SHAP** explanations and a model card for each.
- **The Analyst:** a small local language model (TF-IDF + logistic regression) that answers "why is it slow?" from your own measurements. It never invents a number and sends nothing anywhere.
- **Control and reach:** block, pause or schedule devices through the router firewall, plus a phone view behind a PIN. Runs on Windows and Linux.

---

## 🏆 COMPLETED LEVELS

| LEVEL | THE MISSION | HIGH SCORE |
| :-- | :-- | :-- |
| **ORION**<br/>5G/6G network slicing, team of 6 | AIOps platform for slice classification, congestion forecasting and SLA prediction. **My part:** the ML models and MLOps: MLflow tracking and registry, FP16 ONNX serving, drift monitoring, and an API feeding model KPIs into the dashboard | BiLSTM congestion forecaster, validation AUC-ROC ≈ **0.99** |
| **RADIO SIGNAL QUALITY**<br/>deep learning, team project | Raw I/Q radio to STFT spectrograms to a custom CNN, with Grad-CAM to see what it looks at | **99.07%** test accuracy, ahead of ResNet18 (97.71%) and EfficientNet-B0 (95.29%) |
| **INTRUSION DETECTION**<br/>UNSW-NB15, team of 6 | Reproduce and extend a published IDS study, with a train/test leakage check and Adam, SGD and Newton solvers written from scratch in NumPy | XGBoost F1 **0.896**, ROC AUC **0.958** |
| **MLOPS & DEVOPS PIPELINES**<br/>personal | Reproducible pipeline: FastAPI serving, MLflow, Docker, Jenkins and Kubernetes with SonarQube gates, Prometheus, Grafana and Elasticsearch + Kibana for observability | Reproducible from dev to production |

---

## 💾 SAVE POINTS

| WHEN | WHERE | WHAT |
| :-- | :-- | :-- |
| **Jun – Sep 2026** | **ODDO BHF**, Tunis<br/>Data & MLOps Engineering Intern | Sole developer of an internal HR platform: data sync, audit trail, forecasting that refuses to forecast unless it beats a naive baseline, and a fully local chatbot with no data egress |
| **Jun – Jul 2025** | **KPMG Tech Solutions**<br/>Data & IT Risk Intern | DataCleanFX, a Java / JavaFX tool for migrating, validating, cleaning and auditing structured data |
| **Ongoing** | **IEEE ESPRIT SB**<br/>up to Chair, Computer Society | Strategy, sponsorship, logistics and communications for 5 flagship events; speaker and moderator at SDC 4.0 |

---

## 🥇 TROPHY CABINET

- 📝 **STWiMob 2026 (IEEE WiMob workshop):** paper accepted, *"Latency-Optimized and Explainable Framework for 5G Network Slice Classification"*
- 🟩 **NVIDIA DLI:** Fundamentals of Deep Learning · Generative AI with Diffusion Models · Applications of AI for Anomaly Detection
- ☁️ **Aviatrix** Multicloud Network Associate · **AWS Academy** Cloud Foundations
- 📶 **Huawei HCIA-5G** course, completed
- 🗣️ **Languages:** Arabic (native) · English (C1) · French (B2) · Spanish (A1) · German (A1)

---

## 🧰 INVENTORY

![Python](https://img.shields.io/badge/PYTHON-0d0221?style=flat-square&logo=python&logoColor=05d9e8)
![PyTorch](https://img.shields.io/badge/PYTORCH-0d0221?style=flat-square&logo=pytorch&logoColor=05d9e8)
![TensorFlow](https://img.shields.io/badge/TENSORFLOW-0d0221?style=flat-square&logo=tensorflow&logoColor=05d9e8)
![scikit-learn](https://img.shields.io/badge/SCIKIT--LEARN-0d0221?style=flat-square&logo=scikitlearn&logoColor=05d9e8)
![Pandas](https://img.shields.io/badge/PANDAS-0d0221?style=flat-square&logo=pandas&logoColor=05d9e8)
![MLflow](https://img.shields.io/badge/MLFLOW-0d0221?style=flat-square&logo=mlflow&logoColor=05d9e8)
![ONNX](https://img.shields.io/badge/ONNX-0d0221?style=flat-square&logo=onnx&logoColor=05d9e8)
![FastAPI](https://img.shields.io/badge/FASTAPI-0d0221?style=flat-square&logo=fastapi&logoColor=05d9e8)
![Docker](https://img.shields.io/badge/DOCKER-0d0221?style=flat-square&logo=docker&logoColor=05d9e8)
![Kubernetes](https://img.shields.io/badge/KUBERNETES-0d0221?style=flat-square&logo=kubernetes&logoColor=05d9e8)
![Jenkins](https://img.shields.io/badge/JENKINS-0d0221?style=flat-square&logo=jenkins&logoColor=05d9e8)
![SonarQube](https://img.shields.io/badge/SONARQUBE-0d0221?style=flat-square&logo=sonarqubeserver&logoColor=05d9e8)
![Prometheus](https://img.shields.io/badge/PROMETHEUS-0d0221?style=flat-square&logo=prometheus&logoColor=05d9e8)
![Grafana](https://img.shields.io/badge/GRAFANA-0d0221?style=flat-square&logo=grafana&logoColor=05d9e8)
![Elasticsearch](https://img.shields.io/badge/ELASTICSEARCH-0d0221?style=flat-square&logo=elasticsearch&logoColor=05d9e8)
![PostgreSQL](https://img.shields.io/badge/POSTGRESQL-0d0221?style=flat-square&logo=postgresql&logoColor=05d9e8)
![.NET](https://img.shields.io/badge/.NET_8-0d0221?style=flat-square&logo=dotnet&logoColor=05d9e8)
![Angular](https://img.shields.io/badge/ANGULAR-0d0221?style=flat-square&logo=angular&logoColor=05d9e8)
![Java](https://img.shields.io/badge/JAVA-0d0221?style=flat-square&logoColor=05d9e8)
![SQL](https://img.shields.io/badge/SQL-0d0221?style=flat-square&logoColor=05d9e8)

---

## 🐍 SNAKE MODE

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AhmedBouhlel69/AhmedBouhlel69/output/github-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AhmedBouhlel69/AhmedBouhlel69/output/github-snake.svg"/>
  <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/AhmedBouhlel69/AhmedBouhlel69/output/github-snake.svg" width="100%"/>
</picture>
</div>

---

## 📟 PRESS START

<div align="center">

**Looking for an end-of-studies internship (PFE) in 2027:** MLOps · Data · Telecom AI.

```text
   ╔═══════════════════════════════════╗
   ║   CONTINUE?   [ YES ]    [ YES ]  ║
   ║   ahmed.bouhlel.2003@gmail.com    ║
   ╚═══════════════════════════════════╝
```

`// TODO: finish the side quests. ship the side quests. start new side quests.`

</div>
