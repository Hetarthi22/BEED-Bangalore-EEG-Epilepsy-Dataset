# BEED - Bangalore EEG Epilepsy Dataset

## Project Overview

This project explores the use of machine learning techniques for 
epileptic seizure detection using Electroencephalogram (EEG) data.

The objective is to implement and compare Linear Regression and 
Linear Support Vector Machine (SVM) models and evaluate their 
classification performance.

## Dataset

The Bangalore EEG Epilepsy Dataset (BEED) is obtained from the 
UCI Machine Learning Repository.

| Dataset Information | Description |
| --- | --- |
| Number of Samples | 8,000 |
| Number of Features | 16 |
| Original Number of Classes | 4 |
| Target Variable | y |
| File Format | CSV |
| Missing Values | None |

### Original Class Labels

| Label | Description |
| --- | --- |
| 0 | Healthy subjects |
| 1 | Generalized seizures |
| 2 | Focal seizures |
| 3 | Seizure events |

**Dataset Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/1134/beed)

## Project Objectives

- Understand and preprocess EEG data.
- Implement machine learning models using Scikit-learn.
- Compare Linear Regression and Linear SVM.
- Investigate different regularization parameter values.
- Evaluate model performance using cross-validation.
- Compare accuracy, balanced accuracy, and training time.

## Machine Learning Models

### 1. Linear Regression

Linear Regression is implemented as a baseline model for 
classification.

For binary classification, the target labels are converted 
into 0 and 1. A threshold of 0.5 is used to convert continuous 
predictions into predicted class labels.

- Prediction < 0.5: Class 0
- Prediction >= 0.5: Class 1

### 2. Linear Support Vector Machine (LinearSVC)

LinearSVC is implemented using different values of the 
regularization parameter C.

| Model | C Value |
| --- | --- |
| Linear SVM | 0.01 |
| Linear SVM | 0.1 |
| Linear SVM | 1 |
| Linear SVM | 10 |
| Linear SVM | 100 |

The purpose is to investigate how different regularization 
parameter values affect model performance.

## Methodology

1. Import the required Python libraries.
2. Load and explore the dataset.
3. Separate the features and target variable.
4. Preprocess and standardize the dataset.
5. Apply stratified 5-fold cross-validation.
6. Initialize and train the machine learning models.
7. Generate predictions.
8. Calculate performance metrics.
9. Compare and visualize the results.

## Evaluation Metrics

- **Accuracy:** Proportion of correctly classified samples.
- **Balanced Accuracy:** Average recall across all classes.
- **Training Time:** Time required to train each model.
- **Confusion Matrix:** Comparison of actual and predicted labels.

## Technologies and Libraries

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## How to Run the Project

1. Download or clone this repository.
2. Open the `.ipynb` notebook in Google Colab.
3. Download the BEED dataset from the UCI repository.
4. Upload `BEED_Data.csv` to Google Colab.
5. Run the notebook cells sequentially.
6. Review the results and performance visualizations.

## Results

The performance of Linear Regression and Linear SVM is 
evaluated using stratified 5-fold cross-validation.

The models are compared based on:

- Accuracy
- Balanced Accuracy
- Training Time

The detailed experimental results, tables, and visualizations 
are available in the Google Colab notebook.

## Future Improvements

- Explore additional machine learning models.
- Investigate additional hyperparameter values.
- Implement feature selection and extraction techniques.
- Explore deep learning approaches for EEG classification.
- Evaluate model performance on unseen subjects.

## References

- [Bangalore EEG Epilepsy Dataset](https://archive.ics.uci.edu/dataset/1134/beed)
- [Scikit-learn - Linear Models](https://scikit-learn.org/stable/modules/linear_model.html)
- [Scikit-learn - Support Vector Machines](https://scikit-learn.org/stable/modules/svm.html)

## Authors

- Hetarthi Soni

---
