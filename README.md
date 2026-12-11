<div align="center">

# 🍄 Mushroom Toxicity Classification
**Python · Exploratory Data Analysis · Supervised Learning**

**Portfolio owner & maintainer: [Shubham Tandale](https://github.com/tandaleshubham21)**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

[Notebook](scripts/Mushroom_Classification%20%281%29.ipynb) · [Dataset](Data/mushrooms.csv) · [Visualizations](images/)

</div>

## Project objective
Compare supervised classifiers on the UCI Mushroom dataset, which contains 22 categorical predictors and one target class. Explore feature importance, categorical preprocessing and classification evaluation.

**Safety:** This educational model must not be used to identify wild mushrooms or decide whether a mushroom is safe to eat.

## Analysis workflow
1. Inspect data quality and missing values.
2. Encode categorical attributes.
3. Explore random forest feature importance.
4. Train and compare classification models.
5. Evaluate accuracy, precision, recall, F1 and confusion matrices.

| Model | Evaluation artifact |
| --- | --- |
| Logistic regression | [Confusion matrix](images/lr_confusion_matrix.png) |
| K-nearest neighbors | [Confusion matrix](images/knn_confusion_matrix.png) |
| Random forest | [Confusion matrix](images/rf_confusion_matrix.png) |
| Naive Bayes | [Confusion matrix](images/nb_confusion_matrix.png) |

## Feature analysis

![Feature importance](images/Features%20importance.png)

The original analysis reports odor, spore-print color, gill color and ring type among influential predictors, with random forest the strongest performer. Exact metrics should be reproduced from the notebook before making quantitative performance claims.

## Reproduce locally

```bash
git clone https://github.com/tandaleshubham21/Poisonous-Mushroom-Detector-ML-Classification-.git
cd Poisonous-Mushroom-Detector-ML-Classification-
python -m pip install -r requirements.txt
python -m pip install jupyter
jupyter notebook
```

Open [the notebook](scripts/Mushroom_Classification%20%281%29.ipynb). Adjust dataset paths to point to [Data/mushrooms.csv](Data/mushrooms.csv) as needed.

## Next steps
Record exact held-out metrics, compare categorical encoding methods, check data leakage, prioritize false-negative analysis and add reproducible cross-validation.

---

**Maintained by Shubham Tandale** · [More analytics projects](https://github.com/tandaleshubham21)
