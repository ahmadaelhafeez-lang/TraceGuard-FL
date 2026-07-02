# TraceGuard-FL

> **TraceGuard-FL: A Strictly Validated Explainable Federated Learning Framework for IoT/IIoT Intrusion Detection**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Latest-orange)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Overview

TraceGuard-FL is a reproducible research framework for **privacy-preserving intrusion detection in IoT and IIoT environments** using **Federated Learning**.

Unlike many previous studies that rely on optimistic random train/test splits, TraceGuard-FL introduces a **strict validation protocol** designed to reduce data leakage and produce more realistic performance estimates.

The framework compares:

- Centralized Random Forest
- Centralized HistGradientBoosting
- Federated MLP trained with FedAvg

using the public **Edge-IIoTset** benchmark dataset.

---

# Key Features

- Strict leakage-aware preprocessing
- Duplicate removal
- Identifier removal (IP, MAC, timestamps, ports, etc.)
- Hard validation using unseen attack types
- Centralized vs Federated comparison
- FedAvg implementation
- Explainability-ready outputs
- Automatic performance tables
- Automatic confusion matrices
- Automatic convergence plots
- Publication-ready figures

---

# Repository Structure

```text
TraceGuard-FL/
│
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── CITATION.cff
│
├── src/
│   └── traceguard_fl.py
│
├── notebooks/
│   └── TraceGuard_FL_Colab.ipynb
│
├── data/
│   └── README.md
│
├── figures/
│
├── outputs/
│
└── results/
    └── tracefed_iot_strict_results.csv
```

---

# Dataset

This project uses the public **Edge-IIoTset** dataset.

Kaggle:

https://www.kaggle.com/datasets/mohamedamineferrag/edgeiiotset-cyber-security-dataset-of-iot-iiot

Original paper

Ferrag MA, Friha O, Hamouda D, Maglaras L, Janicke H.

**Edge-IIoTset: A New Comprehensive Realistic Cyber Security Dataset of IoT and IIoT Applications for Centralized and Federated Learning**

IEEE Access, 2022.

---

# Installation

Clone repository

```bash
git clone https://github.com/YOUR_USERNAME/TraceGuard-FL.git

cd TraceGuard-FL
```

Install requirements

```bash
pip install -r requirements.txt
```

---

# Running

Run the strict experiment

```bash
python src/traceguard_fl.py \
    --output-dir outputs \
    --max-rows 100000 \
    --seed 42 \
    --n-clients 5 \
    --fed-rounds 5 \
    --local-epochs 1 \
    --batch-size 512 \
    --lr 0.001 \
    --partition iid
```

Run Non-IID experiment

```bash
python src/traceguard_fl.py \
    --partition noniid \
    --output-dir outputs_noniid
```

---

# Strict Validation Pipeline

The proposed protocol performs:

- Binary label extraction
- Leakage-column removal
- Duplicate removal
- Numeric feature selection
- Missing-value imputation
- Feature standardization
- Hard validation split
- Centralized learning
- Federated learning
- Explainability
- Final evaluation

---

# Models

## Centralized

- Random Forest
- HistGradientBoosting

## Federated

- Multilayer Perceptron (MLP)
- FedAvg aggregation

---

# Evaluation Metrics

The following metrics are automatically reported:

- Accuracy
- Precision
- Recall
- F1-score
- MCC
- False Positive Rate (FPR)
- False Negative Rate (FNR)
- ROC-AUC
- PR-AUC

---

# Reproducibility

Default configuration

| Parameter | Value |
|-----------|------:|
| Random Seed | 42 |
| Max Records | 100000 |
| Clients | 5 |
| Federated Rounds | 5 |
| Local Epochs | 1 |
| Batch Size | 512 |
| Learning Rate | 0.001 |

---

# Results

Example strict validation results

| Model | Accuracy | F1 | MCC |
|------|---------:|------:|------:|
| Random Forest | 95.88% | 97.60% | 0.8296 |
| HistGradientBoosting | **96.94%** | **98.24%** | **0.8688** |
| Federated MLP | 90.83% | 94.89% | 0.5527 |

---

# Output Files

Running the code automatically generates

```
outputs/
│
├── main_results.csv
├── dataset_summary.csv
├── client_distribution.csv
├── feature_importance.csv
├── performance_comparison.png
├── false_alarm_rates.png
├── confusion_matrix_rf.png
├── confusion_matrix_hgb.png
├── confusion_matrix_fedavg.png
└── fedavg_convergence.png
```

---

# Data Availability

Edge-IIoTset is publicly available from Kaggle

https://www.kaggle.com/datasets/mohamedamineferrag/edgeiiotset-cyber-security-dataset-of-iot-iiot

---

# Code Availability

All source code used in this manuscript is available in this repository.

The implementation reproduces all experiments, figures, and evaluation tables reported in the manuscript.

---

# Citation

If you use this repository, please cite both:

- the TraceGuard-FL manuscript
- the Edge-IIoTset dataset paper

---

# License

This project is released under the MIT License.

---

# Contact

Ahmed Abdelhafeez Ibrahim

Applied Science Research Centre

Applied Science Private University

Amman, Jordan

Innovation University

Cairo, Egypt

---

## Acknowledgment

The authors thank the developers of the Edge-IIoTset dataset and the open-source Python community for providing the tools used in this research.

---

**⭐ If this repository helps your research, please consider giving it a star.**
