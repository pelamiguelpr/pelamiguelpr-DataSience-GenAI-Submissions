# Data Science & Generative AI: Notebook Submissions

**Module:** IB2AD0 Data Science & Generative AI, Warwick Business School (2026/27)
**Author:** Pelayo Primo de Rivera

## About this repository

This repository holds my completed notebooks for the module, which I worked through in Google Colab. They follow the full data science workflow: preparing and joining data, exploratory analysis, classical machine learning, and then deep learning and transformer models. Each notebook has my code, its outputs and my written answers to the exercises.

Use the links below to open a notebook on GitHub. Each notebook also has an **Open in Colab** badge at the top, so you can run it.

## Contents

### Part 1: Data preparation and exploratory analysis

| # | Notebook | Topics | Data |
|---|----------|--------|------|
| 1 | [Data and Feature Engineering in pandas](Assignment_1/2_01_data_and_feature_engineering_in_pandas_COMPLETED.ipynb) | Loading data, data types, feature engineering | Module data |
| 2 | [Joining DataFrames](Assignment_2/2_02_Joining_DataFrames_COMPLETED.ipynb) | Inner, left, right and outer joins; checking row counts after a merge | Module data |
| 3 | [Calculated Fields, Indexing and Subsetting](Assignment_3/2_03_Calculated_Fields,_Indexing_and_SubsettingCOMPLETED.ipynb) | Derived columns, `loc`/`iloc`, filtering | Module data |
| 4 | [Transforms and Concatenation](Assignment_4/2_04_Transforms_and_Concatenation_COMPLETED.ipynb) | Reshaping, type conversion, stacking monthly sheets | Sales workbook (`fake_sales.xlsx`) |
| 5 | [Exploratory Data Analysis](Assignment_5/2_05_Exploratory_Data_Analysis_COMPLETED.ipynb) | Missing values, distributions, skew, group comparisons | Titanic |

### Part 2: Classical machine learning

| # | Notebook | Topics | Data |
|---|----------|--------|------|
| 6a | [Linear Regression: Statistics vs Machine Learning](Assignment_6/4_01_Linear_Regression_%28statistics_vs_machine_learning%29_COMPLETED.ipynb) | OLS inference vs predictive modelling, train-test split, LASSO | Boston housing |
| 6b | [Logistic Regression](Assignment_6/4_02_Logistics_Regression_COMPLETED.ipynb) | Binary classification, scaling, accuracy and the confusion matrix | Breast cancer (scikit-learn) |
| 6c | [Decision Trees](Assignment_6/4_01_Decision_Trees_COMPLETED.ipynb) | Tree models, hyperparameter search, precision, recall and F1; choosing a metric from the cost of errors | Breast cancer (scikit-learn) |
| 7a | [Random Forest and Gradient Boosting](Assignment_7/5_01_Random_Forest_and_GBDT_COMPLETED.ipynb) | Ensembles (RF, GBDT, XGBoost), randomised search, overfitting, asymmetric credit risk | Credit data |
| 7b | [Modelling Hackathon](Assignment_7/5_02_Modelling_Hackathon_COMPLETED.ipynb) | End-to-end project: cleaning, encoding, modelling and evaluation | Student performance |

### Part 3: Deep learning and generative AI

| # | Notebook | Topics | Data |
|---|----------|--------|------|
| 8a | [Logistic Regression in PyTorch](Assignment_8/6_01_logistic_regression_in_pytorch_COMPLETED.ipynb) | Tensors, training loops, loss | Breast cancer (scikit-learn) |
| 8b | [Dense Neural Network](Assignment_8/6_02_DNN_101_COMPLETED.ipynb) | Fully connected networks, epochs, batches, architecture comparison | Diabetes (scikit-learn) |
| 8c | [Machine Learning in Practice](Assignment_8/6_03_ML_in_practice_COMPLETED.ipynb) | Under- and overfitting, class imbalance, class weights, thresholds, SMOTE | Synthetic data |
| 9 | [Convolutional Neural Networks](Assignment_9/7_01_convolutional_neural_networks_COMPLETED.ipynb) | Convolution, pooling, batch normalisation, early stopping | Chest X-ray pneumonia (Kaggle) |
| 10 | [Transformers: Backbone and Fine-tuning](Assignment_10/8_01_Transformer_Backbone_and_Finetuning_COMPLETED.ipynb) | BERT embeddings, frozen backbone vs full fine-tuning, sentiment classification | IMDB reviews |

## Repository structure

```
├── Assignment_1/  … Assignment_10/   completed notebooks (one folder per weekly submission)
├── LICENSE
└── README.md
```

## Tools

Python, pandas, NumPy, scikit-learn, XGBoost, imbalanced-learn, PyTorch, Hugging Face Transformers, Matplotlib; run in Google Colab.

## Acknowledgements

The notebook templates and exercises come from the IB2AD0 module teaching materials (Warwick Business School). My completed code, outputs and written answers are my own.

## Licence

This work is released under the [MIT License](LICENSE).
