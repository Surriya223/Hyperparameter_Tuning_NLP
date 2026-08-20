# Task 8 - Hyperparameter Tuning for NLP

## 🎯 Objective

This project demonstrates hyperparameter tuning for an NLP sentiment classification model using:

- GridSearchCV
- RandomizedSearchCV

The goal is to compare a baseline Logistic Regression model with tuned models.

## 📊 Dataset

A balanced custom sentiment dataset containing 300 samples was used.

- 150 Positive samples
- 150 Negative samples

## 🔄 NLP Preprocessing

The following preprocessing steps were applied:

- Lowercase conversion
- Punctuation removal
- Tokenization
- Stopword removal
- Lemmatization

## 🔢 Feature Engineering

TF-IDF (Term Frequency-Inverse Document Frequency) was used to convert text into numerical features.

A Scikit-learn Pipeline was used to combine TF-IDF and Logistic Regression.

## 🤖 Baseline Model

Logistic Regression was trained without hyperparameter tuning.

Baseline Accuracy:

**100%**

## 🔍 GridSearchCV

GridSearchCV was used to perform an exhaustive search over different hyperparameter combinations.

Best Parameters:

- C: 0.01
- Penalty: l2
- Solver: liblinear

Best Cross-Validation Accuracy:

**100%**

Test Accuracy:

**100%**

Training Time:

**5.28 seconds**

## 🎲 RandomizedSearchCV

RandomizedSearchCV was used to efficiently search through hyperparameter combinations.

Best Parameters:

- C: 100
- Penalty: l2
- Solver: liblinear

Best Cross-Validation Accuracy:

**100%**

Test Accuracy:

**100%**

Training Time:

**0.23 seconds**

## 📈 Performance Comparison

| Method | Accuracy | Training Time |
|---|---:|---:|
| Before Tuning | 100% | 0.00 sec |
| GridSearchCV | 100% | 5.28 sec |
| RandomizedSearchCV | 100% | 0.23 sec |

## 🏆 Conclusion

The baseline Logistic Regression model already achieved 100% accuracy on this dataset, so hyperparameter tuning did not improve the accuracy.

However, both GridSearchCV and RandomizedSearchCV successfully searched for optimal hyperparameters.

RandomizedSearchCV completed the search much faster than GridSearchCV on this dataset.

## 🔮 Prediction System

The project includes a user-input prediction system.

Example input:

"This product is amazing and works perfectly!"

Output:

"Prediction (Tuned Model): Positive"

## 📁 Files

- `Task_8_Hyperparameter_Tuning.ipynb` - Complete Google Colab notebook
- `dataset.csv` - Sentiment dataset
- `best_tuned_model.pkl` - Saved tuned Logistic Regression model
- `tuning_comparison_results.csv` - Performance comparison results
- `README.md` - Project documentation

## 🛠 Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn
- Joblib

## ✅ Requirements Covered

- Baseline model
- TF-IDF feature engineering
- GridSearchCV
- RandomizedSearchCV
- Cross-validation
- Best parameters
- Performance comparison
- Training time comparison
- Prediction system
- Saved tuned model
