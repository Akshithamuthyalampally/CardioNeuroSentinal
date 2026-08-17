# CardioNeuro Sentinel

**A Multimodal Deep Learning Framework for Early Prediction and Detection of Cardiovascular Diseases**

CardioNeuro Sentinel is an AI-based multimodal healthcare system that analyzes ECG, EEG, Brain MRI, and clinical records to predict cardiovascular and neurological diseases early, using deep learning, explainable AI, and federated learning for privacy-preserving diagnosis.

---

## 📌 Abstract

Cardiovascular and neurological diseases are leading causes of mortality worldwide, making early prediction essential for timely treatment. This project uses ECG, EEG, Brain MRI, and clinical records with deep learning to predict heart and brain diseases. A Transformer-based multimodal model extracts features from diverse medical data, while a Graph Neural Network (GNN) captures heart–brain relationships. Explainable AI (SHAP and LIME) improves prediction transparency, and Federated Learning enables secure model training while preserving patient privacy.

**Keywords:** Cardiovascular Disease Prediction, Neurological Disease Detection, ECG, EEG, Brain MRI, Transformer, Graph Neural Network, Federated Learning

---

## 🎯 Objectives

- Develop an AI-based system for the early prediction and detection of cardiovascular and neurological diseases.
- Analyze ECG, EEG, Brain MRI, and clinical records using multimodal deep learning techniques.
- Implement a Transformer-based multimodal model for accurate disease prediction.
- Utilize a Graph Neural Network (GNN) to capture the relationship between heart and brain conditions.

---

## ⚙️ System Architecture

```
User (Patient / Clinician)
        │
        ▼
Android Mobile App
├── Dashboard
├── AI Chat
├── History / Medical Reports
└── ECG / EEG / MRI Analysis Modules
        │
        ▼
Backend (API Service)
├── Request routing & orchestration
├── Signal & Image Preprocessing
└── Records store for reports
        │
        ▼
AI / Deep Learning Models
├── ECG CNN Model      → Arrhythmia classification
├── EEG CNN Model      → Brain signal classification
├── MRI CNN Model      → Brain tumor classification
├── Risk Scoring Engine
└── Medical Recommendation Engine
        │
        ▼
Prediction Results
├── Disease Prediction (condition + confidence)
├── Risk Score (Low / Moderate / High)
├── Medical Recommendation
└── Shareable Medical Report
```

---

## 🧠 Proposed Methodology

1. **Data Collection & Preprocessing** — Collect ECG, EEG, Brain MRI, and clinical data; perform denoising, normalization, and feature extraction.
2. **AI Model Development** — CNN models for ECG, EEG, and MRI analysis; XGBoost and Random Forest for disease prediction; outputs integrated through a Risk Scoring Engine.
3. **Application & Backend Development** — Android app with Dashboard, AI Chat, and report management, backed by APIs for preprocessing and prediction.
4. **Prediction & Evaluation** — Generate disease prediction, risk score, and medical recommendations; evaluate using Accuracy, Precision, Recall, F1-Score, and ROC-AUC.

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Signal/Image Models | CNN (ECG, EEG, MRI) |
| Prediction | XGBoost, Random Forest |
| Multimodal Fusion | Transformer, Graph Neural Network (GNN) |
| Explainability | SHAP, LIME |
| Privacy-Preserving Training | Federated Learning |
| Backend | FastAPI |
| Frontend | Android (Kotlin/Java) |

---

## 📊 Datasets

No public dataset provides EEG, ECG, and MRI scans linked to the same patients. Following standard practice in this research area, this project combines three independently sourced, modality-matched public datasets, linked by synthetic Patient IDs for prototype development and validation:

| Modality | Source |
|---|---|
| ECG | [PTB-XL](https://physionet.org/content/ptb-xl/) / [PULSE-ECG/ECGInstruct](https://huggingface.co/datasets/PULSE-ECG/ECGInstruct) |
| EEG | [CHB-MIT](https://physionet.org/content/chbmit/) / [brain-bzh/eegmat-prepro](https://huggingface.co/datasets/brain-bzh/eegmat-prepro) |
| Brain MRI | [Brain Tumor MRI Dataset](https://huggingface.co/datasets/Simezu/brain-tumour-MRI-scan) |

> **Limitation:** Real-world deployment would require a clinically linked, ethics-approved multimodal dataset. Synthetic linkage is used here strictly for prototype validation.

---

## 📁 Repository Structure

```
CardioNeuro-Sentinel/
├── data/
│   ├── ecg/
│   ├── eeg/
│   └── mri/
├── models/
│   ├── ecg_cnn/
│   ├── eeg_cnn/
│   ├── mri_cnn/
│   └── fusion_transformer/
├── backend/
│   └── api/
├── app/                  # Android application
├── notebooks/
├── docs/
└── README.md
```

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/<your-username>/CardioNeuro-Sentinel.git
cd CardioNeuro-Sentinel

# Install dependencies
pip install -r requirements.txt

# Download datasets
python scripts/download_datasets.py

# Train models
python train.py --modality ecg
python train.py --modality eeg
python train.py --modality mri
```

---

## 📈 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

---

## 👥 Team

**Project Guide:** B. Ramji (Assistant Professor)

| Name | Roll No. |
|---|---|
| M. Akshitha | 237R1A67N9 |
| CH. Harshith | 237R1A67L1 |
| J. Sathwika | 247R5A6724 |
| C. Sai Punith | 237R1A67L0 |

Department of CSE (Data Science), CMR Technical Campus

---

## 📚 References

1. Gunata, G., Parisi, M., Ciarambino, F., et al. (2024). *Artificial Intelligence in Cardiac and Neurological Diseases: A Review for Clinical Impact.* Healthcare, 12(13), 1380. [DOI](https://doi.org/10.3390/healthcare12131380)
2. Narotamo, H., Dias, M., Santos, R., Carreiro, A. V., Gamboa, H., & Silveira, M. (2024). *Deep Learning for ECG Classification: A Comparative Study of 1D and 2D Representations and Multimodal Fusion Approaches.* Biomedical Signal Processing and Control. [Link](https://www.sciencedirect.com/science/article/pii/S174680942400199X)
3. Alsekait, D. M., et al. (2024). *Heart-Net: A Multi-Modal Deep Learning Approach for Diagnosing Cardiovascular Diseases.* Computers, Materials & Continua, 80(3), 3967–3990. [DOI](https://doi.org/10.32604/cmc.2024.054591)
4. Qari, S., & Thafar, M. A. (2025). *Brain Stroke Classification Using CT Scans with Transformer-Based Models and Explainable AI.* Diagnostics, 15(19), 2486. [DOI](https://doi.org/10.3390/diagnostics15192486)

---

## 📄 License

This project is developed for academic purposes as part of Project Stage 1 (Review-0), Department of CSE (Data Science), CMR Technical Campus.
