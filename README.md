# Spotify Listener Stats — Data Science & Machine Learning

## Project Overview

An end-to-end Data Science and Machine Learning project focused on analyzing Spotify listener behaviour, evaluating the effectiveness of a new playlist recommendation model through A/B testing, and developing predictive models for user engagement and Premium subscription conversion.

This project combines descriptive statistics, inferential statistics, exploratory data analysis, machine learning and time series analysis to generate actionable business insights.

Developed as part of the **Data Science & AI Mentorship Program by WsCube Tech**.

## Project Objectives

- Understand listener behaviour and engagement patterns.
- Identify factors associated with monthly listening time.
- Evaluate the effectiveness of the new Discover Weekly recommendation model using A/B testing.
- Determine whether the recommendation model influences Premium conversions.
- Predict monthly listening time using regression models.
- Predict Premium subscription conversion using classification models.
- Compare machine learning models and evaluate their generalization performance.
- Analyze daily streaming trends, weekly seasonality and the impact of the recommendation model rollout.

## Dataset

The project uses three datasets provided as part of the course assignment.

| Dataset | Records | Description |
|---|---:|---|
| user_data | 3,200 | User demographics, listening behaviour, subscription status and experiment participation |
| daily_trends | 120 | Daily platform-wide streaming activity |
| data_dictionary | 22 | Column descriptions and dataset documentation |

**Time Series Period:** January 1, 2026 – April 30, 2026.

### Target Variables

- `monthly_minutes` — Regression target for predicting monthly listening time.
- `premium_converted` — Classification target representing final Premium subscription status.

## A/B Testing Experiment

Spotify conducted a six-week experiment to evaluate a new Discover Weekly recommendation model.

- **Control Group:** Users receiving recommendations from the existing model.
- **Test Group:** Users receiving recommendations from the new model.

The experiment is analyzed to determine whether the new recommendation model produces statistically significant and practically meaningful improvements in listening engagement and Premium conversion.

## Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical analysis and hypothesis testing |
| Scikit-learn | Machine learning and model evaluation |
| Statsmodels | Statistical modelling and multicollinearity analysis |
| Jupyter Notebook | Development and documentation |
| Git & GitHub | Version control |

## Project Workflow

### 1. Data Preparation

- Data loading and inspection
- Data type validation
- Missing value analysis
- Duplicate detection
- Data preprocessing
- Data leakage prevention

### 2. Descriptive Statistics and EDA

- Mean, median and mode
- Variance and standard deviation
- Percentiles and quartiles
- Distribution and skewness analysis
- Correlation analysis
- Listener segmentation

### 3. Probability and Sampling

- Basic probability
- Conditional probability
- Statistical independence
- Random sampling
- Population and sample comparisons
- Sampling bias

### 4. Inferential Statistics and A/B Testing

- Null and alternative hypotheses
- 95% confidence intervals
- Independent-samples t-test
- Chi-square test of independence
- Statistical and practical significance
- Experiment evaluation

### 5. Regression Analysis

The following regression algorithms will be implemented and compared:

- Linear Regression
- Ridge Regression
- Lasso Regression

Additional techniques:

- Feature selection
- Feature scaling
- Train-test splitting
- Variance Inflation Factor (VIF)
- Regularization
- Learning curves
- Overfitting and underfitting analysis

### 6. Classification Analysis

The following classification algorithms will be implemented and compared:

- Logistic Regression
- K-Nearest Neighbours (KNN)
- Decision Tree Classifier

Classification will focus exclusively on users who initially subscribed to the Free plan.

Additional techniques:

- Stratified cross-validation
- Feature preprocessing
- Class imbalance analysis
- Model comparison
- ROC curve analysis

### 7. Time Series Analysis

- Daily streaming activity
- Weekly seasonality
- Weekday and weekend comparisons
- Overall streaming trends
- Impact of the March 2 recommendation model rollout

## Model Evaluation Metrics

### Regression Metrics

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| RMSE | Root Mean Squared Error |
| R² | Coefficient of Determination |

### Classification Metrics

| Metric | Description |
|---|---|
| Accuracy | Overall proportion of correct predictions |
| Precision | Reliability of positive predictions |
| Recall | Proportion of actual positives correctly identified |
| F1-Score | Harmonic mean of precision and recall |
| ROC-AUC | Ability to distinguish between positive and negative classes |

## Project Structure

    Spotify-Listener-Stats/
    │
    ├── data/
    │   ├── spotify_listener_dataset(user_data).csv
    │   ├── spotify_listener_dataset(daily_trends).csv
    │   └── spotify_listener_dataset(data_dictionary).csv
    │
    ├── spotify_analysis.ipynb
    ├── requirements.txt
    ├── .gitignore
    └── README.md

## Installation and Setup

### 1. Create a virtual environment

    python -m venv .venv

### 2. Activate the virtual environment

Linux/macOS:

    source .venv/bin/activate

Windows:

    .venv\Scripts\activate

### 3. Install dependencies

    pip install -r requirements.txt

### 4. Launch Jupyter Notebook

    jupyter notebook

Open `spotify_analysis.ipynb` and execute the cells sequentially.

## Business Questions

This project aims to answer the following business questions:

- How much time does a typical Spotify user spend listening?
- What distinguishes regular listeners from power listeners?
- Which behavioural features are associated with listening engagement?
- Does the new recommendation model improve listening time?
- Does the recommendation model increase Premium conversion rates?
- Can machine learning accurately predict user engagement?
- Which Free users are most likely to convert to Premium?
- Which predictive model provides the best balance between performance and generalization?
- Does platform-wide streaming activity support the findings of the A/B experiment?

## Methodological Considerations

- Missing values will be handled using appropriate preprocessing techniques.
- Data leakage will be minimized through training-only preprocessing.
- Existing Premium users will be excluded from conversion prediction.
- Statistical significance will be evaluated alongside practical business significance.
- Machine learning models will be evaluated on unseen data or through cross-validation.
- Correlation will not automatically be interpreted as causation.
- Behavioural feature timing will be considered when assessing the reliability of conversion predictions.

## Project Status

- [x] Data Preparation
- [x] Descriptive Statistics
- [x] Exploratory Data Analysis
- [ ] Probability and Sampling
- [ ] Hypothesis Testing
- [ ] A/B Test Evaluation
- [ ] Regression Modelling
- [ ] Regularization and Learning Curves
- [ ] Classification Modelling
- [ ] Model Evaluation and Comparison
- [ ] Time Series Analysis
- [ ] Business Insights and Recommendations
- [ ] Final Documentation

## Results and Key Findings

To be updated upon completion of the analysis and model evaluation.

## Disclaimer

This project is developed for educational and portfolio purposes using a course-provided dataset. It is not affiliated with, endorsed by, or commissioned by Spotify.

## Acknowledgements

- WsCube Tech — Data Science & AI Mentorship Program
- Python and the open-source Data Science community