# Ecotoxicity Classification Model for PHBV Polymers

A machine learning pipeline for predicting the ecotoxicity of PHBV-based polymers using a Gradient Boosting Classifier. Developed as part of the ANIPH research project at the School of Chemical Engineers, NTUA.

## Repository Structure
```
├── data/
│   ├── ecotoxicity_data.csv           # Full curated dataset
│   ├── ecotoxicity_database.xlsx      # Raw ecotoxicity database
│   ├── final_train_set_ecotoxicity.xlsx
│   ├── final_test_set_ecotoxicity.xlsx
│   ├── sample_20_ecotoxicity.xlsx     # 20-row sample of training set
│   └── mi_scores_ecotoxicity.xlsx     # Mutual information feature scores
├── notebooks/
│   ├── ecotoxicity_data_preprocess.ipynb       # Data preprocessing pipeline
│   ├── ecotoxicity_rf_classifier_no outliers.ipynb  # Model without outlier removal
│   └── ecotoxicity_rf_classifier_outliers.ipynb     # Model with outlier removal
├── plots/
│   ├── Kendall Correlation Heatmap - Ecotoxicity Model.png
│   ├── confusion_matrix_for_train_set_-ecotoxicity_model.png
│   ├── confusion_matrix_for_test_set-_ecotoxicity_model.png
│   ├── shap_bar_plot_Ecotoxicity Model.png
│   └── shap_beeswarm_plot_Ecotoxicity Model.png
└── .gitignore
```
## Author

Alexandros Angelis — NTUA, School of Chemical Engineers