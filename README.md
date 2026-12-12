# Fake News Detection Using Machine Learning

## Project Overview

This project was developed during my Summer Internship at the Indian Institute of Computing and Technology (IICT), from June to July 2026.

The objective is to classify news articles as fake or real using Machine Learning and Natural Language Processing (NLP) techniques.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Dataset

- Source: Kaggle - Fake and Real News Dataset
- Total records: 44,919
- Dataset files: Fake.csv and True.csv
- Label 0: Fake News
- Label 1: Real News
- Training and testing split: 80:20

## Project Workflow

1. Loading fake and real news datasets
2. Assigning class labels
3. Combining both datasets
4. Data cleaning and text preprocessing
5. TF-IDF feature extraction
6. Feature normalization
7. Stratified train-test split
8. Machine learning model training
9. Performance evaluation
10. Sample news classification

## Machine Learning Models

- K-Nearest Neighbors (KNN)
- Logistic Regression
- Random Forest
- Multi-Layer Perceptron (MLP)

## Model Evaluation
### Model Accuracy Comparison

![Model Accuracy Comparison](fake_news_accuracy_comparison.png)

These results are from the original internship notebook evaluations and may be affected by data leakage.

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrices

Random Forest achieved the highest recorded accuracy in the original internship experiment.

## Key Features

- Binary text classification
- Natural Language Processing
- TF-IDF feature extraction
- Comparison of four machine learning algorithms
- Model performance visualization
- Sample news article prediction

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries:

   pip install -r requirements.txt

3. Download the Fake and Real News Dataset from Kaggle.
4. Place Fake.csv and True.csv in the project directory.
5. Open the Jupyter notebook.
6. Run the cells sequentially.

## Limitations and Future Improvements

The original implementation fits the TF-IDF vectorizer before splitting the dataset, which introduces a risk of data leakage.

Future improvements include:

- Fitting TF-IDF only on training data
- Testing on independent news datasets
- Improving model generalization
- Developing an interactive web application

This project is an educational text classification prototype and should not be treated as an independent fact-checking system.

## Learning Outcomes

- Dataset preparation and preprocessing
- Natural Language Processing
- Supervised machine learning
- Text classification
- Model comparison and evaluation
- Data visualization

## Author


Aditi

B.Tech Electronics and Communication Engineering
Manipal Institute of Technology

Developed during the IICT Summer Internship 2026.
