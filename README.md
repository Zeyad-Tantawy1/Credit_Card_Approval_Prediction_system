# 💳 Credit Card Approval Prediction

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

Predicts whether a credit card applicant is a good or bad risk from personal and financial details, using logistic regression as a baseline on a large real-world dataset.

## 📊 Results

Trained on 622,172 rows, tested on 155,543:

| Metric | Value |
|---|---|
| Accuracy | 62.8% |
| Precision | 0.58 |
| Recall | 0.16 |
| F1 | 0.25 |

A linear baseline struggles here: it misses most risky applicants. The
[genetic-algorithm version](https://github.com/Zeyad-Tantawy1/Credit-Card-Approval-Genetic-Algorithm)
adds feature selection and non-linear models.

## ⚙️ How it works

1. Load 438,557 applications and 1,048,575 credit records, remove duplicates, merge on client ID (777,715 rows).
2. Create the target from overdue history, one-hot encode (46 features), scale.
3. 80/20 split, logistic regression, evaluation with accuracy, precision, recall, F1 and a confusion matrix.

## 📁 Data

Download [Credit Card Approval Prediction](https://www.kaggle.com/datasets/rikdifos/credit-card-approval-prediction)
and put `application_record.csv` and `credit_record.csv` in `data/`.

## 🚀 Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook "Credit_Card_Approval_Prediction_system.ipynb"
```

---

Built by **Zeyad Tantawy** · [LinkedIn](https://www.linkedin.com/in/zeyad-tantawy-6a5859314/) · [GitHub](https://github.com/Zeyad-Tantawy1)
