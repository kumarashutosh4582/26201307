# Machine Learning Laboratory Examination 2026

**Student Name:** Ashutosh Kumar  
**Roll Number:** 26201307  
**Course:** Machine Learning Laboratory

## Project Overview

This repository contains the solutions to the three questions assigned in the Machine Learning Laboratory Examination 2026. The implementations use Python and machine learning libraries for data preprocessing, exploratory data analysis, model training, visualisation and evaluation.

## Repository Structure

```text
26201307/
│
├── easy.ipynb
├── moderate.ipynb
├── hard.ipynb
├── README.md
└── requirements.txt
```

## Questions and Implementations

### Q1 – Easy: Breast Cancer Wisconsin Diagnostic

- **Task:** Binary classification using Logistic Regression.
- **Dataset:** Breast Cancer Wisconsin Diagnostic.
- **Input features:** `radius_mean`, `texture_mean`, `perimeter_mean`.
- **Target:** Diagnosis, with Malignant (M) encoded as 1 and Benign (B) as 0.
- **Evaluation:** Confusion matrix, accuracy, precision, recall, F1-score and ROC-AUC.
- **Main objective:** Evaluate the model's ability to identify malignant cases.

### Q2 – Moderate: Glass Classification

- **Task:** Multiclass classification using Decision Trees.
- **Dataset:** Glass Identification.
- **Feature engineering:** Created the feature `Na_plus_K` by adding sodium and potassium.
- **Models:** Decision Trees using Gini and Entropy criteria.
- **Model selection:** Stratified cross-validation and maximum-depth tuning.
- **Evaluation:** Accuracy, classification report, confusion matrix and macro-F1 score.

### Q3 – Hard: Students Performance in Exams

- **Task:** Binary classification using Logistic Regression implemented from scratch.
- **Dataset:** Students Performance in Exams.
- **Input features:** Math score and writing score.
- **Target:** Reading score greater than or equal to 60.
- **Implementation:** NumPy-based sigmoid function, binary cross-entropy loss and gradient descent.
- **Learning rates:** 0.001, 0.01 and 0.1.
- **Benchmark:** Comparison with Scikit-learn Logistic Regression.
- **Evaluation:** Accuracy, precision, recall, F1-score and confusion matrix.

## Common Methodology

- Exploratory Data Analysis (EDA).
- Data cleaning and preprocessing.
- Stratified 80:20 train-test split using `random_state=42`.
- Feature scaling where required.
- Model training and evaluation.
- Visualisation of relevant results.
- Interpretation of model performance and limitations.

## Installation and Execution

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open Jupyter Notebook or JupyterLab:

```bash
jupyter lab
```

4. Open and execute the notebooks in the following order:

   - `easy.ipynb`
   - `moderate.ipynb`
   - `hard.ipynb`

## Dataset Information

The datasets are used for academic and educational purposes. Dataset files are not included in this repository. Obtain the original datasets from their respective sources and place them in the appropriate working directory before executing the notebooks.

- Breast Cancer Wisconsin Diagnostic dataset.
- Glass Identification dataset.
- Students Performance in Exams dataset.

**Note:** Refer to the dataset source and download instructions used in each notebook to obtain the correct files.

## Tools and Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / JupyterLab

---

**Submitted by:** Ashutosh Kumar  
**Roll Number:** 26201307
