# Data Science & Generative AI: Notebook Submissions

**Module:** IB2AD0 Data Science & Generative AI, Warwick Business School (2026/27)
**Author:** Pelayo Primo de Rivera

## About this repository

This repository holds my completed notebooks for the module, which I worked through in Google Colab. They follow the full data science workflow: preparing and joining data, exploratory analysis, classical machine learning, and then deep learning and transformer models. Each notebook has my code, its outputs and my written answers to the exercises.

Use the links below to open a notebook on GitHub. Each notebook also has an **Open in Colab** badge at the top, so you can run it.

## Contents

### Assignment 1: Data preparation and exploratory analysis

| Notebook | Topics | Data |
|----------|--------|------|
| [2.01 Data and Feature Engineering in pandas](Assignment_1/2_01_data_and_feature_engineering_in_pandas_COMPLETED.ipynb) | Loading data, data types, feature engineering | Module data |
| [2.02 Joining DataFrames](Assignment_1/2_02_Joining_DataFrames_COMPLETED.ipynb) | Inner, left, right and outer joins; checking row counts after a merge | Module data |
| [2.03 Calculated Fields, Indexing and Subsetting](Assignment_1/2_03_Calculated_Fields,_Indexing_and_SubsettingCOMPLETED.ipynb) | Derived columns, `loc`/`iloc`, filtering | Module data |
| [2.04 Transforms and Concatenation](Assignment_1/2_04_Transforms_and_Concatenation_COMPLETED.ipynb) | Reshaping, type conversion, stacking monthly sheets | Sales workbook (`fake_sales.xlsx`) |
| [2.05 Exploratory Data Analysis](Assignment_1/2_05_Exploratory_Data_Analysis_COMPLETED.ipynb) | Missing values, distributions, skew, group comparisons | Titanic |

### Assignment 2: Regression and decision trees

| Notebook | Topics | Data |
|----------|--------|------|
| [4.01 Linear Regression: Statistics vs Machine Learning](Assignment_2/4_01_Linear_Regression_%28statistics_vs_machine_learning%29_COMPLETED.ipynb) | OLS inference vs predictive modelling, train-test split, LASSO | Boston housing |
| [4.01 Decision Trees](Assignment_2/4_01_Decision_Trees_COMPLETED.ipynb) | Tree models, hyperparameter search, precision, recall and F1; choosing a metric from the cost of errors | Breast cancer (scikit-learn) |
| [4.02 Logistic Regression](Assignment_2/4_02_Logistics_Regression_COMPLETED.ipynb) | Binary classification, scaling, accuracy and the confusion matrix | Breast cancer (scikit-learn) |

### Assignment 3: Ensemble models and the modelling hackathon

| Notebook | Topics | Data |
|----------|--------|------|
| [5.01 Random Forest and Gradient Boosting](Assignment_3/5_01_Random_Forest_and_GBDT_COMPLETED.ipynb) | Ensembles (RF, GBDT, XGBoost), randomised search, overfitting, asymmetric credit risk | Credit data |
| [5.02 Modelling Hackathon](Assignment_3/5_02_Modelling_Hackathon_COMPLETED.ipynb) | End-to-end project: cleaning, encoding, modelling and evaluation | Student performance |

### Assignment 4: Neural networks and machine learning in practice

| Notebook | Topics | Data |
|----------|--------|------|
| [6.01 Logistic Regression in PyTorch](Assignment_4/6_01_logistic_regression_in_pytorch_COMPLETED.ipynb) | Tensors, training loops, loss | Breast cancer (scikit-learn) |
| [6.02 Dense Neural Network](Assignment_4/6_02_DNN_101_COMPLETED.ipynb) | Fully connected networks, epochs, batches, architecture comparison | Diabetes (scikit-learn) |
| [6.03 Machine Learning in Practice](Assignment_4/6_03_ML_in_practice_COMPLETED.ipynb) | Under- and overfitting, class imbalance, class weights, thresholds, SMOTE | Synthetic data |

### Assignment 5: Computer vision

| Notebook | Topics | Data |
|----------|--------|------|
| [7.01 Convolutional Neural Networks](Assignment_5/7_01_convolutional_neural_networks_COMPLETED.ipynb) | Convolution, pooling, batch normalisation, early stopping | Chest X-ray pneumonia (Kaggle) |

### Assignment 6: Transformers and generative AI

| Notebook | Topics | Data |
|----------|--------|------|
| [8.01 Transformers: Backbone and Fine-tuning](Assignment_6/8_01_Transformer_Backbone_and_Finetuning_COMPLETED.ipynb) | BERT embeddings, frozen backbone vs full fine-tuning, sentiment classification | IMDB reviews |

### Additional notebooks (no exercises)

These module notebooks (3.0X, 6.X and 7.X) have no exercises to submit, so they are kept as reference material in [`Additional_Notebooks/`](Additional_Notebooks/). They are the lecturer's teaching notebooks, unchanged apart from the **Open in Colab** link.

| Notebook | Topics |
|----------|--------|
| [3.0X Statistical Exploratory Data Analysis](Additional_Notebooks/3_0X_Statistical_Exploratory_Data_Analysis.ipynb) | Statistical EDA |
| [6.X Fundamental Mathematics for Deep Learning](Additional_Notebooks/6_X_fundamental_math_for_DL.ipynb) | Optional: the maths behind deep learning |
| [7.X Illustrated Self-Attention](Additional_Notebooks/7_X_illustrated_self_attention_.ipynb) | Optional: self-attention worked through step by step |

## Repository structure

```
├── Assignment_1/ … Assignment_6/   completed notebooks, one folder per assignment
├── Additional_Notebooks/           module notebooks without exercises (reference)
├── LICENSE
└── README.md
```

## Tools

Python, pandas, NumPy, scikit-learn, XGBoost, imbalanced-learn, PyTorch, Hugging Face Transformers, Matplotlib; run in Google Colab.

## Acknowledgements

The notebook templates and exercises come from the IB2AD0 module teaching materials (Warwick Business School). My completed code, outputs and written answers are my own. The notebooks in `Additional_Notebooks/` are by Michael Mortenson (Warwick), from the [module repository](https://github.com/MJMortensonWarwick/ib2ad0_data_science_generativeai), shared under the MIT License.

## Licence

This work is released under the [MIT License](LICENSE).
