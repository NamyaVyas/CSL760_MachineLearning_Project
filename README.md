# CAN Bus Intrusion Detection: Benchmark Recreation & Early Attack Detection

## Overview

This project investigates machine-learning-based intrusion detection in in-vehicle Controller Area Networks (CAN). It recreates an existing CAN intrusion detection benchmark and develops an early-detection approach that aims to identify attacks from their first injected messages.

The project focuses on three attack categories: Denial of Service (DoS), Fuzzy attacks, and Gear/RPM spoofing.

## Methodology

The implementation is divided into three parts:

- **Part A – Benchmark Recreation:** Reproduces the original ICSim benchmark using XGBoost and compares it with Decision Tree, KNN and SVM classifiers. It also investigates data leakage and preprocessing issues that can inflate accuracy.
- **Part B – Early Attack Detection:** Develops a per-message detection model using 12 features derived from CAN message timing, payload changes, ID patterns and learned normal traffic behaviour. Onset-weighted training and a K-of-N alarm rule are used to improve early detection.
- **Part C – Extended Evaluation:** Tests the approach on spoofing attacks, compares it against a rule-based baseline, performs feature ablation and evaluates cross-dataset performance.

## Datasets

The project uses publicly available CAN traffic datasets:

- **CAN-DSX (ICSim):** Simulated normal, DoS and Fuzzy traffic.
- **HCRL Car-Hacking Dataset:** Real-vehicle CAN recordings containing DoS, Fuzzy and Gear/RPM spoofing attacks.

The datasets are not included in this repository and must be obtained separately.

## Requirements

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Joblib
- Jupyter Notebook

Install the required libraries using:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost joblib jupyter
```

## Running the Project

1. Clone or download this repository.
2. Download the required datasets and arrange them in the appropriate directories.
3. Update `DATA_PATH`, `EXTERNAL_PATH`, `CAR_HACKING_DIR` and `OUT_DIR` in the notebook's Settings section to match your local paths.
4. Open `can_ids_benchmark_and_early_detection_v2.ipynb` in Jupyter Notebook.
5. Execute the cells in sequence. Dataset-specific tests can be enabled or disabled through the configuration switches.

The notebook generates evaluation metrics, comparison tables, plots and trained model files in the configured output directory.

## Key Results

- Reproduced the original benchmark with **99.39% accuracy**, compared to the reported 99.23%.
- Detected the first injected message in **70 out of 70 DoS/Fuzzy test attacks**, with a median time-to-detect of approximately **0.90 ms**.
- Improved first-message detection for Gear/RPM spoofing from **57.9% to 93.0%** using onset-weighted training.
- Achieved an attack F1-score of **0.933** in cross-dataset evaluation.
