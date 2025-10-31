Kashif Ayaz Khan
DA25C011


# Multi-Class Model Selection using ROC and PRC Analysis for Landsat Satellite Imagery

## Project Overview

This project provides a comprehensive analysis of various classification models for the multi-class problem of land cover classification using the UCI Landsat Satellite dataset. The primary objective is not simply to achieve high accuracy, but to perform robust model selection by deeply analyzing and interpreting Receiver Operating Characteristic (ROC) curves and Precision-Recall Curves (PRC).

The analysis compares a diverse set of classifiers, from simple baselines to powerful ensembles, and includes an exploration of models designed to perform poorly to better understand the theoretical limits of these evaluation metrics.

---

## Dataset

*   **Name:** Landsat Satellite Dataset
*   **Source:** UCI Machine Learning Repository
*   **Citation:** Blake, C. and Merz, C.J. (1998). UCI Repository of machine learning databases. Irvine, CA: University of California, Department of Information and Computer Science.
*   **Link:** [UCI Statlog (Landsat Satellite) Dataset](https://archive.ics.uci.edu/dataset/146/statlog+landsat+satellite)
*   **Description:** A multi-class dataset with 6 land cover types, 36 spectral features, and pre-defined training and testing splits.

---

## Methodology

The project follows a structured workflow for model training and evaluation:

1.  **Data Preparation:** The raw dataset was loaded, and features were standardized using `StandardScaler` to ensure optimal performance for scale-sensitive models. Labels were encoded into a zero-indexed format.
2.  **Exploratory Data Analysis (EDA):** Initial analysis included visualizing class distributions, feature correlations, and a 2D PCA plot to understand the dataset's structure and separability.
3.  **Model Training:** A wide range of models were trained on the preprocessed data:
    *   **Baselines:** `DummyClassifier` (predicts based on class frequency).
    *   **Standard Classifiers:** `KNeighborsClassifier`, `DecisionTreeClassifier`, `LogisticRegression`, `GaussianNB`, `SVC` (with `probability=True`).
    *   **Advanced Ensembles:** `RandomForestClassifier`, `XGBoost`.
    *   **Poorly Performing Model:** A custom "Mislabeled Classifier" (`LogisticRegression` trained on inverted labels) to test performance below the random-chance baseline.
4.  **Evaluation Strategy:**
    *   **Initial Metrics:** Overall Accuracy and Weighted F1-Score were calculated as a baseline.
    *   **ROC Analysis:** Macro-averaged One-vs-Rest (OvR) ROC curves were generated to evaluate the threshold-independent discriminative power of each model. The Area Under the Curve (AUC) was the primary metric.
    *   **PRC Analysis:** Macro-averaged OvR Precision-Recall curves were generated to assess model performance, which is particularly insightful for classes with varying frequencies. The Average Precision (AP) was the primary metric.

---

## Setup and Installation

To reproduce this analysis, clone the repository and install the required dependencies. It is recommended to use a virtual environment.

```bash
# Clone the repository
git clone https://your-repository-link.git
cd your-repository-directory

# Create and activate a virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`

# Install the required packages
pip install pandas numpy scikit-learn matplotlib seaborn xgboost
```

---

## Key Findings & Visualizations

The ROC and PRC analyses provide a much deeper insight into model performance than simple accuracy scores.

### Macro-Averaged ROC Curves

The ROC curve plots the True Positive Rate vs. the False Positive Rate. An ideal curve hugs the top-left corner (AUC = 1.0), while the diagonal line represents a model with no discriminative power (AUC = 0.5).



*   **Top Performers:** The ensemble models (`RandomForest` and `XGBoost`) demonstrate near-perfect separation ability with an AUC of 0.990.
*   **Strong Performers:** `SVC`, `KNN`, and `LogisticRegression` also show excellent discriminative power (AUC > 0.97).
*   **Baselines:** The `DummyClassifier` correctly sits on the random-chance line (AUC = 0.500). The `Mislabeled Classifier` surprisingly scored slightly above random (AUC = 0.532), an artifact of the multi-class averaging where its systematic errors in some binary sub-problems were offset by accidental correctness in others.

### Macro-Averaged Precision-Recall Curves

The PRC plots Precision vs. Recall. It is especially useful for understanding a model's performance on minority classes. The baseline for a no-skill classifier is the average class prevalence.



*   **Top Performers:** `RandomForest` and `XGBoost` again lead with the highest Average Precision (AP = 0.951). Their curves show that they maintain extremely high precision even as recall increases significantly.
*   **Strong Performers:** `KNN` (AP=0.922) and `SVC` (AP=0.918) are also excellent, showing a robust balance between precision and recall.
*   **Baselines:** The `DummyClassifier` sits at the no-skill level (AP ≈ 0.167). The `Mislabeled Classifier` performs slightly better than this baseline, consistent with the ROC results.

---

## Model Performance Summary

| Model                  | Weighted F1-Score | ROC-AUC | PRC-AP  |
| :--------------------- | :---------------- | :------ | :------ |
| **Random Forest**      | 0.909             | **0.990**   | **0.951**   |
| **XGBoost**            | 0.903             | **0.990**   | **0.951**   |
| **K-Nearest Neighbors**| **0.904**         | 0.979   | 0.922   |
| **SVC**                | 0.893             | 0.985   | 0.918   |
| **Logistic Regression**| 0.830             | 0.976   | 0.871   |
| **Gaussian Naive Bayes** | 0.804             | 0.955   | 0.810   |
| **Decision Tree**      | 0.851             | 0.900   | 0.737   |
| **Mislabeled Classifier**| 0.043             | 0.532   | 0.183   |
| **Dummy Classifier**   | 0.086             | 0.500   | 0.167   |

---

## Final Recommendation

Based on the comprehensive analysis of all curves and metrics, the final recommendation is to use either a **Random Forest** or **XGBoost** classifier for this task.

**Justification:**
While models like SVC and KNN performed exceptionally well, the ensemble methods demonstrated a clear and consistent superiority across the more robust, threshold-independent metrics (ROC-AUC and PRC-AP). They provide the highest discriminative power and the best balance of precision and recall, making them the most reliable and highest-performing choices for this land cover classification problem.

