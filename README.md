# Predictive Maintenance Analytics

## Project Overview

This project explores the use of Machine Learning techniques to identify potential machine failures based on operating conditions.

Using the AI4I 2020 Predictive Maintenance dataset, I performed data exploration, preprocessing, model training, evaluation, and feature importance analysis to develop a classification model for predictive maintenance.

## Objective

The main objective is to analyze industrial machine data and build a model capable of identifying potential failures, with the goal of understanding how data analysis and Machine Learning can support predictive maintenance.

## Dataset

- **Name:** AI4I 2020 Predictive Maintenance Dataset
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)
- **Records:** 10,000
- **Features:** 14 columns
- **Target variable:** Machine failure

The dataset contains information about machine operating conditions, including air temperature, process temperature, rotational speed, torque, and tool wear.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Methodology

1. **Data Exploration:** Analyzed the dataset structure, missing values, duplicates, class distribution, and relationships between variables.
2. **Data Preprocessing:** Selected relevant features, encoded categorical variables, and standardized numerical variables.
3. **Model Training:** Compared Dummy Classifier, Logistic Regression, and Random Forest.
4. **Threshold Selection:** Evaluated different classification thresholds using a validation set and selected 0.3 based on F1-score.
5. **Model Evaluation:** Evaluated the selected model using classification metrics and a confusion matrix.
6. **Feature Importance:** Used Random Forest feature importance and permutation importance to examine the contribution of input variables to model predictions.

## Results

The selected Random Forest model, using a classification threshold of 0.3, achieved the following results:

| Metric | Result |
|---|---:|
| Accuracy | 97.70% |
| Precision | 66.67% |
| Recall | 64.71% |
| F1-score | 65.67% |

### Model Performance

![Model Metrics](images/model_metrics.png)

### Confusion Matrix

| | Predicted: No Failure | Predicted: Failure |
|---|---:|---:|
| Actual: No Failure | 1910 | 22 |
| Actual: Failure | 24 | 44 |

![Confusion Matrix](images/confusion_matrix.png)

The model identified 44 out of 68 failure cases in the test set.

### Failure Distribution

![Failure Distribution](images/failure_distribution.png)

### Feature Importance

The permutation importance analysis identified the following variables as the most relevant for the model's predictions:

1. Torque
2. Rotational speed
3. Tool wear
4. Air temperature
5. Process temperature

![Feature Importance](images/feature_importance.png)

These results describe the model's behavior and do not establish causal relationships.

## Limitations

- The dataset is public and simulated, so it may not fully represent real industrial operating conditions.
- The target variable is imbalanced, with significantly fewer failure cases than normal cases.
- The model still produces false negatives, meaning some failures are not detected.
- The test set was inspected during earlier model comparisons and threshold exploration. Therefore, the final results should be interpreted with this methodological limitation in mind.
- Further validation with real industrial data would be necessary before considering practical implementation.

## Future Improvements

- Explore additional techniques to address class imbalance.
- Test other classification algorithms and hyperparameter configurations.
- Improve failure detection while controlling false alarms.
- Evaluate the model using a completely untouched test set.
- Validate the approach with real industrial data.

## Repository Structure

```text
predictive-maintenance-analytics/
├── README.md
├── notebooks/
│   └── predictive_maintenance_analysis.ipynb
└── .gitignore
```

## Author

Developed as an individual Data Science and Machine Learning portfolio project.
