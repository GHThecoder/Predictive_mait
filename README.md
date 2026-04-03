<div align="center">

# ⚙️ Predictive Maintenance Lab

### *Turn sensor signals into failure foresight — before the line stops.*

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
<br/>

```
   ██████╗ ██████╗ ███████╗██████╗ ██╗ ██████╗ ████████╗
   ██╔══██╗██╔══██╗██╔════╝██╔══██╗██║██╔═══██╗╚══██╔══╝
   ██████╔╝██████╔╝█████╗  ██████╔╝██║██║   ██║   ██║
   ██╔═══╝ ██╔══██╗██╔══╝  ██╔══██╗██║██║   ██║   ██║
   ██║     ██║  ██║███████╗██║  ██║██║╚██████╔╝   ██║
   ╚═╝     ╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝╚═╝ ╚═════╝    ╚═╝
```

**Industrial AI · Classification · Interactive dashboards**

[Overview](#-overview) · [Stack](#-tech-stack) · [Dataset](#-dataset) · [Quick start](#-quick-start)

</div>

---

## ✨ Overview

This project explores **predictive maintenance** on industrial equipment: sensor readings (temperature, speed, torque, tool wear) are used to understand **machine failure** and compare **classical ML** pipelines — from preprocessing and scaling to **ROC-AUC** evaluation.

The workflow lives in a single Jupyter story: **explore → engineer features → train → compare models**.

---

## 🧰 Tech Stack

| Layer | Tools |
|--------|--------|
| **Data** | `pandas`, `numpy` |
| **Viz** | `matplotlib`, `seaborn`, **Plotly** (interactive charts) |
| **ML** | `scikit-learn` (pipelines, `ColumnTransformer`, Logistic Regression, **SVM**, Decision Tree, **Random Forest**) |
| **Boosting** | **XGBoost** (`XGBClassifier`) |

---

## 📊 Dataset

**[AI4I 2020](https://archive.ics.uci.edu/ml/datasets/AI4I+2020+Predictive+Maintenance+Dataset)** predictive maintenance records — included as `ai4i2020.csv` in this repo.

Typical fields include process/air temperature, rotational speed, torque, tool wear, product type, and failure indicators (e.g. **TWF**, **HDF**, **PWF**, **OSF**, **RNF**).

---

## 🚀 Quick start

```bash
git clone https://github.com/GHThecoder/Predictive_mait.git
cd Predictive_mait
```

Create an environment and install dependencies (adjust versions to match your setup):

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux

pip install numpy pandas matplotlib seaborn plotly scikit-learn xgboost jupyter
```

Open the notebook:

```bash
jupyter notebook predictive_matianance.ipynb
```

---

## 📁 Project layout

```
Predictive_mait/
├── README.md
├── ai4i2020.csv
└── predictive_matianance.ipynb   # Main analysis & models
```

---

<div align="center">

**Built with curiosity and caffeine ☕**

*If this README helped you, a ⭐ on the repo keeps the gears turning.*

</div>
