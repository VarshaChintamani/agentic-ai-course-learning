
# Day 27 – Traditional Machine Learning and Baselines

## 1. What is Machine Learning?

Machine Learning (ML) is a branch of Artificial Intelligence.

It allows computers to learn patterns from data and make predictions without explicitly programming every decision.

Example:

Instead of writing rules to identify spam emails, we provide examples of spam and non-spam emails.

The model learns patterns that help classify new emails.

## 2. Types of Machine Learning

### Supervised Learning

The model learns using labeled data.

Examples:
- Spam detection.
- House price prediction.
- Sentiment classification.

### Unsupervised Learning

The model finds patterns in data without predefined labels.

Examples:
- Customer segmentation.
- Grouping similar documents.
- Finding unusual patterns.

### Reinforcement Learning

An agent learns by interacting with an environment and receiving rewards or penalties.

Examples:
- Game-playing agents.
- Robotics.
- Decision-making systems.

## 3. Classification and Regression

### Classification

Classification predicts a category.

Examples:
- Spam or Not Spam.
- Positive or Negative.
- Fraud or Not Fraud.

### Regression

Regression predicts a numerical value.

Examples:
- House prices.
- Temperature.
- Sales revenue.

## 4. Common Traditional ML Algorithms

### Linear Regression

Used to predict continuous numerical values.

Example:
Predicting house prices using:
- Area
- Number of bedrooms
- Location-related features

### Logistic Regression

Used for classification problems.

Despite its name, it is commonly used to predict categories.

Example:
Predicting whether an email is spam.

### Decision Tree

Makes decisions using a tree-like structure of conditions.

Example:

- Is income greater than a threshold?
- Is credit history good?
- Based on the answers, predict loan approval.

### Random Forest

Combines multiple decision trees to produce a prediction.

It often provides more stable results than a single decision tree.

### Support Vector Machine (SVM)

Finds a decision boundary that separates different classes.

### K-Nearest Neighbors (KNN)

Predicts based on the nearest examples in the training data.

## 5. What is a Baseline Model?

A baseline is a simple reference model used to understand whether a more complex model provides meaningful improvement.

Example:

Suppose we are building a spam detection model.

- Baseline accuracy: 70%
- Logistic Regression accuracy: 85%
- Random Forest accuracy: 88%

The baseline helps us understand whether our improvements are useful.

## 6. Why Are Baselines Important?

- They provide a starting point.
- They help compare different models.
- They prevent unnecessary complexity.
- They reveal whether a complex model actually improves results.

A complex model is not automatically a better model.

## 7. Model Evaluation Metrics

### Accuracy

Percentage of total predictions that are correct.

Accuracy = Correct Predictions / Total Predictions

### Precision

Out of all positive predictions, how many were actually positive?

### Recall

Out of all actual positive examples, how many did the model identify?

### F1 Score

Combines precision and recall into one metric using their harmonic mean.

F1 = 2 × (Precision × Recall) / (Precision + Recall)

### Confusion Matrix

A table showing:
- True Positives
- True Negatives
- False Positives
- False Negatives

## 8. Overfitting and Underfitting

### Overfitting

The model learns the training data too closely, including noise.

It performs well on training data but poorly on unseen data.

### Underfitting

The model is too simple to learn the important patterns.

It performs poorly on both training and test data.

## 9. Traditional ML vs Deep Learning

| Traditional ML | Deep Learning |
|---|---|
| Often works well with structured data | Often works well with complex data |
| Usually requires manual feature engineering | Can learn useful features automatically |
| Often needs fewer computational resources | Can require significant computational resources |
| Includes algorithms like Random Forest | Uses multi-layer neural networks |

## 10. Connection to LLMs

Modern LLMs are based on deep learning.

Traditional ML concepts are still useful for understanding:
- Training and evaluation.
- Model performance.
- Overfitting.
- Generalization.
- Baseline comparisons.

## 11. Important Terms

| Term | Meaning |
|---|---|
| Machine Learning | Learning patterns from data |
| Classification | Predicting categories |
| Regression | Predicting numerical values |
| Baseline | Simple reference model |
| Overfitting | Learning training data too closely |
| Underfitting | Failing to learn important patterns |
| Precision | Correctness of positive predictions |
| Recall | Coverage of actual positive examples |

## 12. Key Takeaways

- Machine Learning helps computers learn from data.
- Supervised learning uses labeled examples.
- Unsupervised learning finds patterns without labels.
- Classification predicts categories.
- Regression predicts numerical values.
- Baselines help compare models.
- Evaluation metrics help measure model performance.

## 13. Revision Questions

1. What is Machine Learning?
2. What are the three main types of Machine Learning?
3. What is the difference between classification and regression?
4. What is a baseline model?
5. What is overfitting?
6. What is the difference between precision and recall?
7. How is traditional ML different from deep learning?
