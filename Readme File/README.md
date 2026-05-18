# Feature Selection Techniques and Their Impact on Classification Accuracy

## Repository Overview

This repository contains the complete research work, implementation, documentation, and presentation materials for the project:

# **Feature Selection Techniques and Their Impact on Classification Accuracy**

The project focuses on analyzing how different feature selection techniques influence the performance of machine learning classification algorithms. Feature selection plays an important role in improving model accuracy, reducing overfitting, lowering computational complexity, and enhancing interpretability.

The research evaluates various feature selection approaches including:

- Filter Methods
- Wrapper Methods
- Embedded Methods

These techniques are tested using multiple machine learning classification algorithms such as:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)

The project demonstrates how selecting relevant features improves classification performance and overall machine learning efficiency.

---

# Author Information

## Kunal Aryan
Department of Computer Science & Engineering  
Chitkara University, Punjab, India

---

# Research Objectives

The primary objectives of this research are:

- To study different feature selection techniques
- To reduce irrelevant and redundant features from datasets
- To improve machine learning classification accuracy
- To compare the performance of different classifiers
- To analyze computational efficiency after feature reduction
- To evaluate the impact of dimensionality reduction on model performance

---

# Key Features

- Data preprocessing and cleaning
- Feature scaling and normalization
- Multiple feature selection techniques
- Machine learning model implementation
- Performance evaluation using classification metrics
- Graphical analysis and visualization
- Accuracy comparison before and after feature selection

---

# Technologies and Tools Used

| Tool / Technology | Purpose |
|-------------------|----------|
| Python | Programming Language |
| Jupyter Notebook | Development Environment |
| Google Colab | Cloud Execution |
| Pandas | Data Analysis |
| NumPy | Numerical Computation |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning Library |

---

# Feature Selection Techniques Used

## 1. Filter Methods
- Correlation-Based Selection
- Chi-Square Test
- ANOVA F-Test

### Advantages
- Fast execution
- Low computational cost
- Easy implementation

---

## 2. Wrapper Methods
- Recursive Feature Elimination (RFE)
- Sequential Feature Selection

### Advantages
- Better optimization
- Higher accuracy

### Disadvantages
- Computationally expensive

---

## 3. Embedded Methods
- Random Forest Feature Importance
- Lasso Regression

### Advantages
- Efficient and accurate
- Reduces overfitting

---

# Machine Learning Models Implemented

| Model | Description |
|-------|-------------|
| Logistic Regression | Linear Classification Algorithm |
| Decision Tree | Tree-Based Classification |
| Random Forest | Ensemble Learning Method |
| Support Vector Machine (SVM) | High-Dimensional Classification |
| K-Nearest Neighbors (KNN) | Distance-Based Classification |

---

# Project Workflow

```text
Dataset Collection
        ↓
Data Preprocessing
        ↓
Feature Encoding & Scaling
        ↓
Feature Selection
        ↓
Train-Test Split
        ↓
Model Training
        ↓
Model Evaluation
        ↓
Performance Comparison
        ↓
Final Results
```

---

# Evaluation Metrics

The following metrics were used to evaluate model performance:

## Accuracy

```text
Accuracy = (TP + TN) / (TP + TN + FP + FN)
```

## Precision

```text
Precision = TP / (TP + FP)
```

## Recall

```text
Recall = TP / (TP + FN)
```

## F1-Score

```text
F1-Score = 2 × (Precision × Recall) / (Precision + Recall)
```

## Additional Metrics
- ROC-AUC Score
- Confusion Matrix
- Cross Validation Score

---

# Experimental Results

| Model | Accuracy Before Feature Selection | Accuracy After Feature Selection |
|-------|----------------------------------|---------------------------------|
| Logistic Regression | 89% | 92% |
| Decision Tree | 84% | 88% |
| Random Forest | 93% | 98% |
| SVM | 91% | 95% |
| KNN | 87% | 90% |

---

# Major Findings

- Feature selection significantly improved classification accuracy.
- Removing irrelevant features reduced training time.
- Random Forest achieved the best overall performance.
- Wrapper and embedded methods outperformed basic filter methods.
- Dimensionality reduction improved model interpretability.

---

# Repository Structure

```text
Feature-Selection-Techniques-and-their-impacts-on-classification-accuracy-2210991824/
│
├── Ipr submission proof/
│   └── Conference publication proof and screenshots
│
├── Report and PPT/
│   ├── Research Paper
│   ├── Project Report
│   └── Presentation PPT
│
├── source code/
│   ├── Python implementation files
│   ├── Jupyter notebooks
│   └── Machine learning models and evaluation scripts
│
└── Readme file/
    └── README.md
```

---

# Implementation Overview

The implementation phase involved:

1. Importing and preprocessing the dataset
2. Handling missing values and duplicate records
3. Encoding categorical variables
4. Applying feature scaling
5. Implementing feature selection techniques
6. Training machine learning models
7. Evaluating classification performance
8. Visualizing results using graphs and plots

---

# Visualizations Included

The repository contains:
- Accuracy comparison graphs
- Feature importance plots
- Correlation heatmaps
- ROC curves
- Confusion matrices

---

# Advantages of Feature Selection

- Improves model accuracy
- Reduces overfitting
- Faster model training
- Lower memory usage
- Better data interpretability
- Removes noisy and redundant features

---

# Future Scope

Future enhancements can include:

- Deep learning-based feature selection
- AutoML integration
- Hybrid optimization algorithms
- Large-scale real-world datasets
- Genetic Algorithm based optimization
- Multi-class classification problems

---

# References

1. I. Guyon and A. Elisseeff, “An Introduction to Variable and Feature Selection,” Journal of Machine Learning Research, 2003.

2. L. Breiman, “Random Forests,” Machine Learning, 2001.

3. R. Kohavi and G. H. John, “Wrappers for Feature Subset Selection,” Artificial Intelligence, 1997.

4. F. Pedregosa et al., “Scikit-learn: Machine Learning in Python,” Journal of Machine Learning Research, 2011.

---

# License

This project is developed for academic and educational purposes only.

---

# GitHub Topics

```text
machine-learning
feature-selection
classification
python
random-forest
scikit-learn
data-science
artificial-intelligence
dimensionality-reduction
research-project
```
