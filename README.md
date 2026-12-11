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
- [x] Probability and Sampling
- [x] Hypothesis Testing
- [x] A/B Test Evaluation
- [x] Regression Modelling
- [x] Regularization and Learning Curves
- [x] Classification Modelling
- [x] Model Evaluation and Comparison
- [x] Time Series Analysis
- [x] Business Insights and Recommendations
- [x] Final Documentation

## Results & Key Findings

### 1. Listener Behaviour & Engagement

- The average monthly listening time was **666.05 minutes**, with a median of 657 minutes.
- Monthly listening time exhibited a slightly right-skewed distribution.
- Users listening for at least **790 minutes/month** were identified as highly engaged listeners, while those exceeding or reaching **916 minutes/month** were classified as power listeners.
- Weekly listening sessions showed the strongest positive correlation with monthly listening time (**r = 0.72**).
- Ad interactions exhibited a negative correlation of −0.51 with listening time, which weakened to −0.13 when analyzing Free users exclusively, suggesting subscription-related confounding.

### 2. A/B Testing & Recommendation System

The new Discover Weekly recommendation model demonstrated a statistically significant improvement in listener engagement.

| Metric | Control Group | Test Group |
|---|---:|---:|
| Average monthly listening time | 612.99 min | 715.90 min |
| Premium conversion rate | 13.42% | 24.16% |

**Key outcomes:**

- **16.79%** increase in average monthly listening time.
- **10.74 percentage-point** increase in Premium conversion rate.
- **80.05%** relative improvement in Premium conversions.
- Both listening engagement and Premium conversion differences were statistically significant (p < 0.001).

These findings support the effectiveness of the new recommendation model, assuming valid experimental randomization.

### 3. Regression Model Performance

Linear Regression, Ridge Regression and Lasso Regression were evaluated to predict monthly listening minutes.

| Model | Test R² | Test MAE |
|---|---:|---:|
| Linear Regression | 0.7091 | 78.76 min |
| Ridge Regression | 0.7091 | 78.76 min |
| Lasso Regression | 0.7089 | 78.74 min |

**Best model: Linear Regression**

- **RMSE:** 98.07 minutes
- **MAE:** 78.76 minutes
- **R²:** 0.7091
- **RMSE reduction over baseline:** 46.08%

The model explained approximately 71% of the variance in monthly listening time.

Regularization provided no meaningful performance improvement, making ordinary Linear Regression the preferred model due to its simplicity and interpretability.

VIF analysis found no substantial multicollinearity among the selected predictors.

### 4. Premium Conversion Classification

Classification models were trained on 2,262 initially Free users, of whom 428 converted to Premium, representing an overall conversion rate of 18.92%.

| Model | Mean Cross-Validation ROC-AUC |
|---|---:|
| Balanced Logistic Regression | **0.6315** |
| K-Nearest Neighbors | 0.5589 |
| Decision Tree | 0.5056 |
| Depth-Restricted Decision Tree | 0.5561 |

Balanced Logistic Regression achieved the strongest cross-validation ROC-AUC.

**Logistic Regression — Held-out test performance:**

| Metric | Score |
|---|---:|
| Accuracy | 53.42% |
| Precision | 19.21% |
| Recall | 45.35% |
| F1-score | 0.2699 |
| ROC-AUC | 0.5166 |

The classification analysis revealed significant challenges associated with class imbalance, limited predictive signal and model generalization.

Although Logistic Regression was selected as the preferred candidate for further investigation, none of the evaluated classifiers demonstrated sufficient predictive performance for production deployment.

### 5. Time Series Analysis

Daily streaming activity was analyzed across 120 days, from January 1 to April 30, 2026.

| Metric | Observed Change |
|---|---:|
| Weekend vs. weekday streaming | ~38% higher |
| Post-rollout daily streaming minutes | +15.35% |
| Post-rollout daily active users | +10.87% |
| Post-rollout minutes per active user | +4.10% |

- Saturday recorded the highest average streaming activity.
- Average daily streaming minutes increased from approximately 2.096 million before the recommendation model rollout to 2.418 million afterward.
- Both active-user growth and increased individual listening contributed to the observed aggregate growth.
- The time series findings were directionally consistent with the A/B testing results, although the observational comparison cannot independently establish causation.

### 6. Business Recommendations

- Continue monitoring the performance of the new recommendation system following its rollout.
- Use percentile-based listener segmentation to develop personalized engagement and retention strategies.
- Optimize infrastructure capacity around higher weekend streaming demand.
- Track individual listening engagement alongside aggregate streaming growth.
- Investigate more informative pre-conversion features before deploying Premium conversion prediction models.
- Validate proposed promotional and retention strategies through controlled experiments.

### Overall Conclusion

The analysis demonstrates how descriptive statistics, hypothesis testing, supervised machine learning and time series analysis can be combined to evaluate recommendation systems, understand listener behaviour and support data-driven business decisions.

While the recommendation model demonstrated statistically significant improvements in engagement and Premium conversions, the classification experiments highlighted the importance of honest model evaluation, appropriate performance metrics and recognizing the limitations of available data.

## Disclaimer

This project is developed for educational and portfolio purposes using a course-provided dataset. It is not affiliated with, endorsed by, or commissioned by Spotify.

## Acknowledgements

- WsCube Tech — Data Science & AI Mentorship Program
- Python and the open-source Data Science community