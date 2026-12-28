# Titanic Survival Prediction

Simple classification project that predicts whether a passenger survived the sinking of the Titanic using passenger data. 

# Workflow

- Data exploration
    - Verification of available data, shapes and missing values,
    - Plots to visualize how the survival numbers are distributed by class, sex, age, No. of siblings / spouses aboard and No. of parents / children aboard
- Split
    - 80/20 train/test split, done before preprocessing to avoid data leakage
- Preprocessing (training set only)
    - 'Sex' changed to 0/1
    - Missing 'Embarked' values filled using moda
    - 'Embarked' values one-hot encoded
    - Missing 'Age' values inputed with IterativeImputor
- Class balancing
    - RandomOverSampler applied to the training set only
- Modeling
    - Logistic Regression, Gradient Boosting and Random Forest
- Evaluation
    - classification reports on the untouched test set

# Dataset

Titanic Dataset
https://www.kaggle.com/datasets/yasserh/titanic-dataset

# Requirements

- Python 3.8+
- Numpy
- Pandas
- Matplotlib
- Scikit-learn(1.2 or newer)
- Imbalanced-learn