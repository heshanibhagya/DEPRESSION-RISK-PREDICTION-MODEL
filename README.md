<div align="center">

# 🧠 Depression Risk Prediction Model

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-Boosting-189F50?style=for-the-badge)](https://xgboost.readthedocs.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)]()

<br/>

> **A machine learning system for early depression risk identification — supporting mental health awareness through data-driven insights.**

<br/>

*⚠️ Disclaimer: This project is intended for research and educational purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment. If you or someone you know is struggling with mental health, please consult a qualified healthcare professional.*

</div>

---

## 📖 About The Project

Depression is one of the most prevalent mental health disorders worldwide, yet it often goes undetected until it reaches a critical stage. Early identification of risk factors can play a pivotal role in prevention and timely intervention.

This project presents a **machine learning-based depression risk prediction system** that processes user data to classify individuals into potential risk levels. By training and benchmarking multiple classification algorithms across the same dataset, this project enables a thorough comparative study to determine which model best generalises to unseen data — contributing meaningfully to mental health research and awareness tooling.

**Key objectives:**
- Preprocess and clean real-world mental health survey data for model readiness
- Train, evaluate, and compare six distinct ML classifiers
- Identify the most reliable model for depression risk classification
- Provide a reusable, well-documented codebase for further research

---

## ✨ Features

- 🔍 **Multi-Model Benchmarking** — Six ML algorithms trained and evaluated on the same dataset for an apples-to-apples comparison
- 🧹 **Data Preprocessing Pipeline** — Handles missing values, categorical encoding, and feature scaling to ensure clean inputs
- 📊 **Comprehensive Evaluation Metrics** — Each model is assessed using accuracy, precision, recall, F1-score, and confusion matrices
- 📈 **Visualisation Support** — Performance plots and feature importance charts for interpretability
- 🔮 **Risk Prediction** — Generate depression risk level predictions for new input data
- 📓 **Modular Notebooks** — Each model lives in its own self-contained Jupyter Notebook for clarity and ease of exploration

---

## 🤖 Machine Learning Models Used

Each notebook below is fully self-contained — covering data loading, preprocessing, model training, hyperparameter tuning, and evaluation.

| # | Notebook | Algorithm | Type |
|---|----------|-----------|------|
| 1 | [`Decission_tree.ipynb`](Decission_tree.ipynb) | Decision Tree | Tree-Based |
| 2 | [`KNN_Classifier.ipynb`](KNN_Classifier.ipynb) | K-Nearest Neighbours | Instance-Based |
| 3 | [`Logistic_Regression.ipynb`](Logistic_Regression.ipynb) | Logistic Regression | Linear Model |
| 4 | [`Random_Forest.ipynb`](Random_Forest.ipynb) | Random Forest | Ensemble (Bagging) |
| 5 | [`SVM.ipynb`](SVM.ipynb) | Support Vector Machine | Kernel-Based |
| 6 | [`XGBoost_Model.ipynb`](XGBoost_Model.ipynb) | XGBoost | Ensemble (Boosting) |

> 💡 **Tip:** Start with `Logistic_Regression.ipynb` for a baseline, then explore `Random_Forest.ipynb` and `XGBoost_Model.ipynb` for stronger predictive performance.

---

## 🛠️ Prerequisites & Installation

### System Requirements

- Python **3.8** or higher
- pip package manager
- Jupyter Notebook or JupyterLab

### Step 1 — Clone the Repository

```bash
git clone https://github.com/your-username/DEPRESSION-RISK-PREDICTION-MODEL.git
cd DEPRESSION-RISK-PREDICTION-MODEL
```

### Step 2 — Create a Virtual Environment *(recommended)*

```bash
python -m venv venv

# Activate on macOS/Linux
source venv/bin/activate

# Activate on Windows
venv\Scripts\activate
```

### Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

If a `requirements.txt` is not yet present, install the core libraries manually:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost jupyter
```

### Core Dependencies at a Glance

| Library | Version | Purpose |
|---------|---------|---------|
| `numpy` | ≥ 1.21 | Numerical computation |
| `pandas` | ≥ 1.3 | Data manipulation & analysis |
| `matplotlib` | ≥ 3.4 | Data visualisation |
| `seaborn` | ≥ 0.11 | Statistical plotting |
| `scikit-learn` | ≥ 1.0 | ML models & evaluation utilities |
| `xgboost` | ≥ 1.5 | Gradient boosting classifier |
| `jupyter` | ≥ 1.0 | Interactive notebook environment |

### Step 4 — Launch Jupyter Notebook

```bash
jupyter notebook
```

Your browser will open the Jupyter interface. From there, navigate to any notebook to begin.

---

## 🚀 Usage Instructions

### Running a Model Notebook

1. **Open** any notebook from the project root in Jupyter (e.g., `Random_Forest.ipynb`)
2. **Update the dataset path** in the data loading cell to point to your local data file:
   ```python
   df = pd.read_csv('data/your_dataset.csv')
   ```
3. **Run all cells** sequentially using `Kernel > Restart & Run All`
4. **Review outputs** — each notebook will print evaluation metrics and render visualisation plots inline

### Making Predictions on New Data

After training, pass new input data through the trained model's `predict()` method:

```python
import numpy as np

# Example: provide feature values in the correct order
new_sample = np.array([[25, 1, 3, 0, 2, 1, 4, 0]])  # adjust to your feature schema

risk_prediction = model.predict(new_sample)
print(f"Predicted Depression Risk Level: {risk_prediction[0]}")
```

### Comparing Model Performance

To compare all models side by side, note the evaluation output at the bottom of each notebook. A summary table like the following can be assembled manually or via a dedicated comparison script:

```
Model                  Accuracy    F1-Score    AUC
─────────────────────────────────────────────────
Logistic Regression    XX.XX%      X.XXX       X.XXX
K-Nearest Neighbours   XX.XX%      X.XXX       X.XXX
Decision Tree          XX.XX%      X.XXX       X.XXX
Support Vector Machine XX.XX%      X.XXX       X.XXX
Random Forest          XX.XX%      X.XXX       X.XXX
XGBoost                XX.XX%      X.XXX       X.XXX
```

---

## 📁 Project Structure

```
DEPRESSION-RISK-PREDICTION-MODEL/
│
├── 📓 Decission_tree.ipynb        # Decision Tree classifier
├── 📓 KNN_Classifier.ipynb        # K-Nearest Neighbours classifier
├── 📓 Logistic_Regression.ipynb   # Logistic Regression classifier
├── 📓 Random_Forest.ipynb         # Random Forest ensemble model
├── 📓 SVM.ipynb                   # Support Vector Machine classifier
├── 📓 XGBoost_Model.ipynb         # XGBoost gradient boosting model
│
├── 📂 data/                       # Dataset directory (add your data here)
│   └── dataset.csv
│
├── 📂 outputs/                    # Saved model files & evaluation plots
│
├── requirements.txt               # Python dependencies
├── LICENSE                        # MIT License
└── README.md                      # Project documentation
```

---

## 🤝 Contributing

Contributions are what make the open-source community such a remarkable place to learn and grow. Any contributions you make are **greatly appreciated**.

1. **Fork** the repository
2. **Create** your feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Commit** your changes with a clear message:
   ```bash
   git commit -m "feat: add cross-validation to Random Forest notebook"
   ```
4. **Push** to your branch:
   ```bash
   git push origin feature/your-feature-name
   ```
5. **Open a Pull Request** and describe your changes

### Reporting Issues

Found a bug or have a suggestion? Please [open an issue](../../issues) with a clear title and description.

---

## 📜 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for full details.

```
MIT License — Copyright (c) 2025 [Your Name]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files, to deal in the Software
without restriction, including without limitation the rights to use, copy,
modify, merge, publish, distribute, sublicense, and/or sell copies of the
Software, subject to the conditions in the full license text.
```

---

## 🙏 Acknowledgements

- [scikit-learn Documentation](https://scikit-learn.org/stable/documentation.html)
- [XGBoost Documentation](https://xgboost.readthedocs.io/en/stable/)
- The open-source mental health research community for making datasets and findings publicly available

---

<div align="center">

Made with ❤️ in the interest of mental health awareness

⭐ If this project helped you, please consider giving it a star!

</div>
