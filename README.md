# 🏥 AarogyaEye — AI Diabetic Retinopathy Screening

![GitHub repo size](https://img.shields.io/github/repo-size/RahulSaiYellapu/AarogyaEye)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-active-brightgreen)
![Made with](https://img.shields.io/badge/Made%20with-Python%20%7C%20TensorFlow%20%7C%20Flutter-blue)

> **AarogyaEye** is a multimodal AI system for early, affordable, and non-invasive screening of **Diabetic Retinopathy (DR)** and **Anemia** using ordinary smartphone cameras — designed for rural and semi-urban India.

🔗 **[Live Demo](https://RahulSaiYellapu.github.io/AarogyaEye)** — Try the interactive web demo

---

## 📌 Problem Statement

- India has **80+ million diabetic patients** — Diabetic Retinopathy is a leading cause of preventable blindness
- Anemia diagnosis usually requires blood tests, which are inaccessible in rural areas
- Severe shortage of ophthalmologists and pathologists in rural India
- Existing screening tools are expensive and not portable

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔬 DR Detection | 5-class grading: No DR, Mild, Moderate, Severe, Proliferative |
| 👁️ Anemia Screening | Non-invasive detection via conjunctiva images |
| 🧠 Multimodal AI | Image + patient metadata (Age, HbA1c, diabetes duration) |
| 🔥 Grad-CAM++ | Visual heatmap explanations for clinical trust |
| 📴 Offline Mode | Fully on-device inference — no internet required |
| 📄 PDF Reports | Bilingual reports in Hindi + English |
| 📱 Mobile-First | Flutter app for Android and iOS |



User Input (Image + Patient Data)
│
▼
┌─────────────────────┐
│  Image Preprocessing │  ← CLAHE, Augmentation, Resize
└─────────┬───────────┘
▼
┌─────────────────────┐    ┌──────────────────────┐
│  EfficientNet-B4    │    │  Patient Metadata     │
│  Feature Extractor  │    │  (Tabular Features)   │
└─────────┬───────────┘    └──────────┬────────────┘
└──────────┬────────────────┘
▼
┌──────────────────┐
│  Multimodal Fusion│
└────────┬─────────┘
▼
┌──────────────────┐
│  Classification  │  → 5-class DR Grade
│  + Grad-CAM++    │  → Heatmap Overlay
└──────────────────┘


---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| **Model Training** | Python, TensorFlow/Keras |
| **Architecture** | EfficientNet-B4 (Transfer Learning) |
| **Explainability** | Grad-CAM++ |
| **Image Processing** | OpenCV, Albumentations, CLAHE |
| **Mobile Deployment** | Flutter + tflite_flutter |
| **Model Optimization** | TensorFlow Lite (INT8 Quantization) |
| **Database** | SQLite (local scan history) |

---

## 📊 Datasets

| Disease | Dataset |
|---|---|
| Diabetic Retinopathy | [APTOS 2019](https://www.kaggle.com/c/aptos2019-blindness-detection) |
| Diabetic Retinopathy | [IDRiD](https://ieee-dataport.org/open-access/indian-diabetic-retinopathy-image-dataset-idrid) |
| Anemia | [Eyes-Defy-Anemia (Kaggle)](https://www.kaggle.com/) |

---

## 📈 Model Performance

| Metric | Score |
|---|---|
| Quadratic Weighted Kappa (QWK) | **0.847** |
| Average Confidence | **91%** |
| Inference Time | **< 280ms** |
| Model Size (quantized) | **18.4 MB** |

---

## 👨‍💻 Author

**Yellapu Rahul Sai**  
GitHub: [@RahulSaiYellapu](https://github.com/RahulSaiYellapu)

---

## 📄 License

MIT License — Built with passion and care for rural healthcare in India

---

## 🏗️ System Architecture
