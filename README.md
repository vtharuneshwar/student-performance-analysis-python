# Student Performance Analysis – Python

This project analyzes a public **Students Performance in Exams** dataset and predicts each student's average exam score using Python.

## Dataset

- Source: Kaggle – "Students Performance in Exams" dataset.
- Size: 1,000 rows with math, reading, writing scores and demographic information.

## Tools & Libraries

- Python, Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn (train/test split, preprocessing, Random Forest)

## What I did

- Loaded and explored the dataset to understand distributions and relationships.
- Created a new target variable `avg_score` from math, reading and writing scores.
- Encoded categorical features and trained a Random Forest regression model.
- Evaluated the model using R² and MAE and observed key patterns in the data.

## Key Insights

- Students who completed the test preparation course tend to have higher average scores.
- Reading and writing scores are highly correlated, indicating similar performance in these subjects.
- The model achieves an R² of approximately R2: 0.9940648305905497 with an MAE of about MAE: 0.5277666666666646 score points.
