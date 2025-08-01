## Title – Name of the project or dataset.
AE-MVF: Adaptive Ensemble of Multivariate Filters for Feature Selection in Medical Diagnosis

---

## Description

This repository contains the official Python implementation of the **AE-MVF** (Adaptive Ensemble of Multivariate Filters) framework as proposed in the PeerJ Computer Science submission:

> **Al-Adwan, S.**, Abdullah, S., Alweshah, M., et al. (2025). *Adaptive Ensemble of Multivariate Filters with Harris Hawks Optimization for Feature Selection in Medical Diagnosis* (submitted to PeerJ Computer Science).

AE-MVF integrates two multivariate feature selection filters—**Multivariate Mutual Information (MMI)** and **XGBoost feature importance**—using dynamically optimized weights and subset size via the **Harris Hawks Optimization (HHO)** algorithm.



## Dataset Information

The model has been evaluated on 22 publicly available medical datasets obtained from:

- [UCI Machine Learning Repository](https://archive.ics.uci.edu)
- [KEEL Dataset Repository](https://www.keel.es)
- [Scikit-feature Repository](https://jundongl.github.io/scikit-feature/)
- [Kaggle](https://www.kaggle.com)

Example datasets: Diagnostic, Colon, Leukemia, Prostate_GE, Heart, Pima-diabetes.  
Each dataset must be in CSV format with the class label in the last column.


## 🧾 Code Information

| File | Description |
|------|-------------|
| `ae_mvf_pipeline.py` | Single script combining MMI, XGBoost, and HHO for feature selection and evaluation |

Key components in the script:
- MMI scoring using entropy
- XGBoost Gain-based importance
- Weighted feature score fusion
- HHO optimization for weights and number of features
- Evaluation with XGBoost classifier

---

## Usage Instructions

1. **Install the required packages**

```bash
pip install -r requirements.txt
```

2. **Run the pipeline**

```bash
python ae_mvf_pipeline.py
```

Make sure to configure the dataset loading section in the script by setting:
- Dataset path
- Target variable column
- Number of features
- Any specific pre-processing options

3. **Expected Output**
- Selected feature indices
- Accuracy, precision, recall, error rate
- Summary tables and plots (if enabled)

---

##  Requirements

- Python 3.9
- numpy
- pandas
- scikit-learn
- xgboost
- matplotlib (optional for plotting)

Install using:

```bash
pip install -r requirements.txt
```

---

##  Methodology Overview

1. **Preprocessing**
   - Mean imputation for missing values
   - Normalization to [0, 1]

2. **Scoring**
   - Compute MMI and XGBoost scores
   - Normalize both to [0, 1]

3. **Optimization**
   - Harris Hawks Optimization (HHO) dynamically adjusts:
     - Weight for MMI (w1)
     - Weight for XGBoost (w2)
     - Number of selected features (k)
   - Objective: maximize classification accuracy with minimal feature count

4. **Evaluation**
   - XGBoost classifier
   - 10-fold stratified cross-validation
   - Accuracy, precision, recall, and error rate reported

---

## Citation

Please cite the following if you use this code:

```
@article{AlAdwan2025AEMVF,
  title={Adaptive Ensemble of Multivariate Filters with Harris Hawks Optimization for Feature Selection in Medical Diagnosis},
  author={Safaa Al-Adwan and Salwani Abdullah and Mohammed Alweshah and others},
  journal={PeerJ Computer Science},
  year={2025},
  note={Submitted}
}
```

---

## License & Contribution Guidelines

- License: MIT License
- Contributions: Open to suggestions, please use GitHub Issues or Pull Requests

---

##  Contact

For inquiries or collaboration:
**Safaa Al-Adwan**  
p115554@siswa.ukm.edu.my

