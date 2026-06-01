# Ecotoxicity Classification Model for PHBV Polymers

This repository contains all the files used for the paper titled "Machine Learning-Based Classification Models for Predicting Cytotoxicity and Ecotoxicity of PHBV-Based Polymers" by Alexandros Angelis. The study focuses on developing a classification model to predict the ecotoxicity of PHBV-based polymers using machine learning techniques.

## Table of Contents

- [Data](#data)
  - [ecotoxicity_data.csv](#ecotoxicity_datacsv)
  - [ecotoxicity_database.xlsx](#ecotoxicity_databasexlsx)
  - [final_train_set_ecotoxicity.xlsx](#final_train_set_ecotoxicityxlsx)
  - [final_test_set_ecotoxicity.xlsx](#final_test_set_ecotoxicityxlsx)
  - [sample_20_ecotoxicity.xlsx](#sample_20_ecotoxicityxlsx)
  - [mi_scores_ecotoxicity.xlsx](#mi_scores_ecotoxicityxlsx)
- [Notebooks](#notebooks)
  - [ecotoxicity_data_preprocess.ipynb](#ecotoxicity_data_preprocessipynb)
  - [ecotoxicity_rf_classifier_no outliers.ipynb](#ecotoxicity_rf_classifier_no-outliersipynb)
  - [ecotoxicity_rf_classifier_outliers.ipynb](#ecotoxicity_rf_classifier_outliersipynb)
- [Plots](#plots)

## Data

This folder contains all data files used in the study.

#### ecotoxicity_data.csv
The full curated ecotoxicity database including all features and metadata used for model development.

#### ecotoxicity_database.xlsx
The raw ecotoxicity dataset compiled from literature, containing polymer composition descriptors and toxicity labels.

#### final_train_set_ecotoxicity.xlsx
The final training set (80% of the dataset) after stratified splitting, used for model training and cross-validation.

#### final_test_set_ecotoxicity.xlsx
The final test set (20% of the dataset) used for independent model evaluation.

#### sample_20_ecotoxicity.xlsx
A 20-row sample of the training set for inspection and reporting purposes.

#### mi_scores_ecotoxicity.xlsx
Mutual information scores for each feature relative to the target variable, used for feature selection analysis.

## Notebooks

#### ecotoxicity_data_preprocess.ipynb
Data preprocessing pipeline including missing value handling, IQR outlier detection, one-hot encoding, and feature scaling. All transformations are fitted exclusively on the training set.

#### ecotoxicity_rf_classifier_no outliers.ipynb
Main classification pipeline using the Gradient Boosting Classifier without outlier removal. Includes model selection, Optuna hyperparameter tuning, applicability domain assessment, and SHAP explainability analysis.

#### ecotoxicity_rf_classifier_outliers.ipynb
Alternative classification pipeline with outlier removal applied during preprocessing, used for comparison with the main pipeline.

## Plots

Contains all figures generated during the analysis:
- Kendall correlation heatmap of numerical features
- Confusion matrices for training and test sets
- SHAP bar plot and beeswarm plot for model interpretability

## Author

Alexandros Angelis — NTUA, School of Chemical Engineers