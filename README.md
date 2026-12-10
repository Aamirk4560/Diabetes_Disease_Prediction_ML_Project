# 🩺 Diabetes Disease Prediction: Comparing Classical ML Classifiers

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)

Diabetes is a common chronic disease, and early detection matters for managing it well. This project builds and compares supervised classifiers that predict whether a patient has diabetes from routine health measurements. It also measures how much **data cleaning (IQR outlier removal) and model tuning** change each model's results.

---

## 🎯 Objectives

* Explore the data and understand which clinical features relate to diabetes.
* Clean the data and remove outliers using the **IQR method**.
* Train and compare **K-Nearest Neighbors, Naive Bayes, Decision Tree and Random Forest**.
* Evaluate with clinically meaningful metrics (**sensitivity, specificity, precision, false positive rate**), not only accuracy.
* Compare each model **before ("Non Improved") and after ("Improved")** preprocessing and tuning.

---

## 📂 Dataset

A diabetes dataset with **8 numeric health features** and a binary `label` (1 = diabetic, 0 = non-diabetic). It has no missing values.

| Feature | Description |
|---|---|
| `preg` | Number of pregnancies |
| `glucose` | Plasma glucose concentration |
| `bp_diastolic` | Diastolic blood pressure (mm Hg) |
| `skin_triceps` | Triceps skin-fold thickness (mm) |
| `insulin` | 2-hour serum insulin |
| `bmi` | Body mass index |
| `pedigree` | Diabetes pedigree function (genetic risk score) |
| `age` | Age in years |

> The notebooks read the data from a local path (`D:/DataSets/diabetes.csv`). To run them, place `diabetes.csv` next to the notebooks and update the `read_csv` path.

---

## 🔬 Workflow

```
Load data ─► EDA (stats, histograms, box plots, correlation heatmap)
          ─► IQR outlier removal
          ─► Train/test split (stratification checked with class counts)
          ─► Train KNN · Naive Bayes · Decision Tree · Random Forest
          ─► Confusion matrix ─► Accuracy · Sensitivity · Specificity · Precision · Error · FPR
```

1. **Exploratory data analysis:** descriptive statistics, feature distributions, box plots for outliers, and a correlation heatmap to find the strongest predictors (glucose, BMI, age).
2. **Outlier handling:** an IQR filter (Q1 − 1.5·IQR, Q3 + 1.5·IQR) applied to every feature in the "Improved" notebooks.
3. **Modeling:** each algorithm has a baseline ("Non Improved") notebook and an "Improved" notebook, so you can see the effect of cleaning and tuning (for example, Decision Tree with `entropy` and `max_depth=4`).
4. **Evaluation:** a reusable function computes every metric from the confusion matrix, with a heatmap.

---

## 📊 Results

Results on the held-out test split, taken from the saved notebook outputs:

| Model | Version | Accuracy | Sensitivity (recall) | Specificity | Precision |
|---|---|---|---|---|---|
| Random Forest | Non Improved | 87.2% | 80.4% | 91.1% | 83.5% |
| Random Forest | **Improved** | **91.7%** | **89.5%** | 92.5% | 81.0% |
| Decision Tree | Non Improved | 73.4% | 65.2% | 78.0% | 62.5% |
| Decision Tree | Improved | 84.0% | 35.8% | 98.8% | 90.5% |
| KNN | Improved | 79.6% | 64.2% | 84.3% | 55.7% |

**Key takeaways**

* **Random Forest** gives the best balance of metrics, and outlier removal improves both accuracy and sensitivity.
* The tuned **Decision Tree** has high specificity but low sensitivity, so it misses many diabetic patients. For a screening tool, **sensitivity matters more than raw accuracy**.
* Looking past accuracy shows trade-offs a single metric would hide.

### ⚠️ Limitations and next steps

* The notebooks duplicate the dataset (`pd.concat([data, data])`) **before** the train/test split. Identical rows can then end up in both train and test, which **inflates the reported scores**. The next iteration will remove this step and evaluate on a clean split.
* Use **stratified k-fold cross-validation** and `GridSearchCV` instead of a single split.
* Add **ROC-AUC** and precision-recall curves, and tune the decision threshold for higher recall.
* Try gradient boosting (XGBoost / LightGBM) and SHAP for feature explanations.

---

## 🗂️ Repository Structure

| File | Purpose |
|---|---|
| `Non Improved *.ipynb` / `.pdf` | Baseline models (KNN, Decision Tree, Random Forest) without outlier removal |
| `Improved *.ipynb` / `.pdf` | The same models after IQR outlier removal and tuning |
| `Improved ML Algorithms.ipynb` | All four classifiers (KNN, Naive Bayes, Decision Tree, Random Forest) side by side |
| `Accuracy Tester.ipynb` | Quick metric comparison across models |
| `random_forest_tree` | Exported tree structure from the Random Forest |
| `*.pptx`, `Project.ppt` | Project presentation slides |

PDF exports of each notebook are included so you can read the results without running anything.

---

## 🚀 How to Run

```bash
git clone https://github.com/Aamirk4560/Diabetes_Disease_Prediction_ML_Project.git
cd Diabetes_Disease_Prediction_ML_Project
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook "Improved ML Algorithms.ipynb"
```

---

## 🛠️ Tech Stack

Python · Pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Jupyter Notebook

---

## 👨‍💻 Author

**Aamir Ali**, Data Analyst & Data Engineer · MS Data Science (NED University)
[GitHub](https://github.com/Aamirk4560) · [LinkedIn](https://www.linkedin.com/in/aamir-ali-4275a21a3/)
