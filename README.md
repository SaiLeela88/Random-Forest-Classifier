# 🌸 Iris Flower Classification Using Random Forest Classifier

## 1. Project Overview

This project focuses on classifying Iris flowers into three different species using the Random Forest Classifier, a supervised Machine Learning algorithm.

The model predicts the flower species based on four important measurements: sepal length, sepal width, petal length, and petal width.

The project uses Python and Scikit-learn to perform data collection, exploratory data analysis, feature selection, model training, prediction, evaluation, and hyperparameter experimentation.

## 2. Project Objective

The main objective is to build a Machine Learning classification model that accurately identifies Iris flower species based on their physical measurements.

The model classifies flowers into three categories:

- Setosa
- Versicolor
- Virginica

## 3. Dataset Description

The project uses the built-in Iris dataset available in Scikit-learn.

The dataset contains 150 observations and four input features.

### Input Features

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal |
| Sepal Width | Width of the sepal |
| Petal Length | Length of the petal |
| Petal Width | Width of the petal |

### Target Variable

Species – The flower category to be predicted.

The three target classes are Setosa, Versicolor, and Virginica.

## 4. Technologies and Libraries Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 5. Project Workflow

### Step 1: Import Libraries

Imported the required Python libraries for data manipulation, visualization, model building, and evaluation.

### Step 2: Data Collection

Loaded the Iris dataset using `load_iris()` from Scikit-learn and converted it into a Pandas DataFrame.

Explored the dataset using:
- First five records
- Dataset shape
- Dataset information
- Descriptive statistics
- Target class names

### Step 3: Exploratory Data Analysis (EDA)

Performed EDA to understand the dataset and identify patterns.

Activities included:
- Checking missing values
- Checking duplicate records
- Analyzing species distribution
- Visualizing feature distributions
- Creating pair plots
- Generating a feature correlation heatmap

### Step 4: Feature Selection

Selected four independent variables:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

The dependent variable is the Iris flower species.

### Step 5: Train-Test Split

Divided the dataset into training and testing sets.

- Training data: 80%
- Testing data: 20%
- Random state: 42
- Stratified sampling: Applied to maintain class distribution.

### Step 6: Model Building

Implemented the Random Forest Classifier using Scikit-learn.

The initial model configuration:

- Number of estimators: 100
- Maximum depth: 3
- Criterion: Gini
- Random state: 42

Trained the model using the training dataset.

### Step 7: Prediction

Used the trained model to predict Iris flower species from the testing dataset.

Also tested the model with a new flower measurement to predict its species.

### Step 8: Model Evaluation

Evaluated model performance using:

- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score
- Classification Report

Visualized the confusion matrix using a Seaborn heatmap.

### Step 9: Hyperparameter Experimentation

Compared four Random Forest configurations by changing:

- Number of estimators
- Maximum depth
- Splitting criterion

The configurations were:

| Model | Estimators | Max Depth | Criterion |
|---|---:|---:|---|
| Model 1 | 50 | 2 | Gini |
| Model 2 | 100 | 3 | Gini |
| Model 3 | 200 | 5 | Entropy |
| Model 4 | 100 | None | Entropy |

Compared their accuracy scores and identified the best-performing configuration.

## 6. Visualizations

The project includes:
- Species distribution chart
- Feature distribution histograms
- Pair plot for feature relationships
- Feature correlation heatmap
- Confusion matrix heatmap
- Random Forest model accuracy comparison chart

## 7. Key Learning Outcomes

Through this project, I gained practical experience in:

- Understanding supervised Machine Learning
- Working with classification algorithms
- Performing exploratory data analysis
- Selecting relevant features
- Splitting datasets into training and testing sets
- Building and training a Random Forest model
- Making predictions on new data
- Evaluating classification models
- Understanding hyperparameter tuning
- Comparing model performance

## 8. Conclusion

The Random Forest Classifier was implemented using the Iris dataset to classify flowers into Setosa, Versicolor, and Virginica species.

The dataset was divided into 80% training data and 20% testing data. The model was trained using four input features: sepal length, sepal width, petal length, and petal width.

Different hyperparameter configurations were tested by changing the number of trees, maximum depth, and splitting criterion. The model was evaluated using Accuracy Score, Confusion Matrix, Precision, Recall, and F1-score.

The best-performing configuration was identified by comparing the accuracy scores of the different models.

---

## 9. Repository Structure

```text
Random-Forest-Classifier/
│
├── Random Forest Classifier .ipynb
├── README.md
└── .gitignore
```

## 10. Author

**Sai Leela**

GitHub: [SaiLeela88](https://github.com/SaiLeela88)
