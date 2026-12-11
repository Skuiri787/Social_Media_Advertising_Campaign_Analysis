<div align="center">

# 📊 Social Media Advertising Campaign Analysis

### Campaign Performance, ROI Insights & Conversion Rate Prediction

**A data analytics and supervised machine learning project exploring 300,000 social media advertising campaigns across four platforms.**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-Modeling-EC6B23)](https://xgboost.readthedocs.io/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

</div>

---

## 🎯 Project Objective

This project analyzes social media advertising campaign data to understand campaign performance, identify the factors associated with return on investment (ROI), segment campaigns into performance profiles, and evaluate whether conversion rates can be reliably predicted from the available campaign attributes.

The analysis covers **300,000 campaign records** across Instagram, Facebook, Twitter, and Pinterest. It combines exploratory data analysis, statistical hypothesis testing, ROI analysis, clustering, and supervised regression modelling.

An important part of the project is evaluating model performance honestly. Rather than forcing a high accuracy score, the project checks whether the supplied features contain enough information to predict conversion rates on unseen data.

## 📁 Dataset Overview

| Attribute | Description |
|---|---|
| Records | 300,000 campaign records |
| Original features | 16 columns |
| Engineered features | 23 columns after feature engineering |
| Social channels | Instagram, Facebook, Twitter, Pinterest |
| Missing values | 0 in the original dataset |
| Duplicate rows | 0 fully duplicated rows |
| Target variable | `Conversion_Rate` |

### Main Features

| Feature | Description |
|---|---|
| `Campaign_ID` | Campaign reference identifier |
| `Target_Audience` | Intended audience demographic |
| `Campaign_Goal` | Campaign objective |
| `Duration` | Campaign duration |
| `Channel_Used` | Advertising platform |
| `Conversion_Rate` | Campaign conversion rate and prediction target |
| `Acquisition_Cost` | Campaign acquisition cost |
| `ROI` | Return on investment |
| `Location` | Campaign location |
| `Language` | Campaign language |
| `Clicks` | Number of clicks |
| `Impressions` | Number of impressions |
| `Engagement_Score` | Campaign engagement score |
| `Customer_Segment` | Customer segment |
| `Date` | Campaign date |
| `Company` | Associated company |

> **Data-quality note:** There are no fully duplicated rows, but `Campaign_ID` is repeated in 44,908 records. It is therefore treated as a reference field rather than a unique row key and is excluded from model predictors.

## 🛠️ Tools & Technologies

- **Language:** Python
- **Data manipulation:** Pandas, NumPy
- **Data visualization:** Matplotlib, Seaborn
- **Statistical analysis:** SciPy
- **Machine learning:** Scikit-learn, XGBoost
- **Methods:** EDA, Pearson correlation, one-way ANOVA, Bonferroni correction, MiniBatchKMeans, PCA, regression, hyperparameter tuning, stacking ensemble
- **Environment:** Jupyter Notebook

## ⚙️ Project Workflow

### 1. Data Loading & Inspection
- Loaded and inspected 300,000 campaign records.
- Reviewed data types, distributions, missing values, and duplicate records.
- Checked repeated campaign identifiers.

### 2. Data Cleaning & Feature Engineering
- Converted `Acquisition_Cost` from currency-formatted text into a numeric column.
- Extracted numeric campaign duration into `Duration_Days`.
- Parsed dates using the dataset's day-month-year format.
- Derived `Month`, `Quarter`, and `DayOfWeek`.
- Engineered efficiency metrics:
  - Click-through rate (CTR)
  - Cost per click
  - Cost per impression

### 3. Exploratory Data Analysis
- Examined the distribution of conversion rates and campaign metrics.
- Explored numeric relationships and correlations.
- Compared campaign categories and monthly conversion-rate trends.
- Investigated campaign performance across channels and goals.

### 4. Statistical Hypothesis Testing
- Used Pearson correlation to examine linear relationships between numeric variables and conversion rate.
- Used one-way ANOVA to compare conversion rates across campaign categories.
- Applied a Bonferroni check to reduce the risk of over-interpreting multiple comparisons.
- Considered effect size and business relevance alongside statistical significance.

### 5. ROI & Campaign Performance Analysis
- Compared average ROI across advertising channels.
- Evaluated ROI across campaign goals.
- Examined channel-level clicks, impressions, CTR, and engagement.
- Used channel and goal comparisons to identify practical differences in campaign performance.

### 6. Campaign Segmentation
- Applied **MiniBatchKMeans** to group campaigns using performance-related variables.
- Selected two clusters using the silhouette-score comparison.
- Used PCA to visualize campaign profiles.
- Interpreted the clusters as descriptive campaign segments, not as causal explanations.

### 7. Predictive Modelling
Built a leakage-conscious regression workflow to predict `Conversion_Rate`.

Models evaluated:
- Dummy Mean Baseline
- Linear Regression
- Ridge Regression
- Random Forest Regressor (hyperparameter tuned)
- XGBoost Regressor (hyperparameter tuned)
- Stacking Regressor

The dataset was split into **80% training data and 20% testing data**. Encoding and scaling were fitted on the training data only. Model performance was evaluated using **R²** and **RMSE**.

### 8. Model Diagnostics & Statistical Reality Check
- Compared actual and predicted conversion rates.
- Inspected residual behaviour.
- Compared real-target performance with shuffled-target performance using a permutation test.
- Avoided claiming predictive performance that was not supported by held-out evaluation.

## 📈 Key Insights

### 1. Conversion Rate Shows Very Little Variation Across Time
- Overall mean conversion rate: approximately **8.00%**.
- Monthly averages ranged from approximately **7.95% to 8.04%**.
- The data does not indicate a meaningful monthly conversion-rate trend.

### 2. Numeric Campaign Features Have Almost No Linear Relationship with Conversion Rate
- The largest absolute Pearson correlation reported was approximately **0.003**.
- Acquisition cost, clicks, impressions, CTR, engagement, duration, and ROI showed negligible linear relationships with conversion rate.
- The available numeric variables do not provide a useful linear signal for conversion-rate prediction.

### 3. Conversion-Rate Differences Across Categories Are Negligible
- Channel was statistically significant at the unadjusted 0.05 level, but the result did not pass the Bonferroni check.
- The best-to-worst channel mean conversion-rate gap was only about **0.06 percentage points**.
- Location, campaign goal, target audience, language, and customer segment did not show statistically significant differences in the reported ANOVA tests.

### 4. Pinterest Has Substantially Lower Average ROI
| Channel | Mean ROI |
|---|---:|
| Instagram | 4.01 |
| Twitter | 4.00 |
| Facebook | 3.99 |
| Pinterest | 0.72 |

- Pinterest's mean ROI was approximately **82% lower** than the other three channels.
- Pinterest also had lower average clicks, impressions, and engagement in the dataset.
- This is a descriptive finding from observational data; it does not prove that the platform itself causes lower ROI.

### 5. Campaign Goal Has Little Impact on Average ROI
| Campaign Goal | Mean ROI |
|---|---:|
| Product Launch | 3.19 |
| Increase Sales | 3.18 |
| Brand Awareness | 3.17 |
| Market Expansion | 3.17 |

The difference in average ROI across campaign goals is small compared with the gap observed between Pinterest and the other channels.

### 6. Two Campaign Segments Were Identified

| Segment | Share | Average Acquisition Cost | Mean ROI | Average Clicks |
|---|---:|---:|---:|---:|
| High-spend cluster | 52% | 11,018.06 | 3.63 | 27,055 |
| Lean cluster | 48% | 4,224.21 | 2.69 | 8,529 |

The high-spend cluster has higher average spend, clicks, CTR, and ROI. These are descriptive profiles and should not be interpreted as proof that increasing spend will automatically improve ROI.

## 🤖 Model Performance

The best-performing model was tuned XGBoost, but its test performance was effectively the same as the mean baseline.

| Model | Test R² | RMSE |
|---|---:|---:|
| XGBoost (tuned) | 0.000021 | 0.040506 |
| Dummy Mean Baseline | -0.000012 | 0.040507 |
| Stacking Ensemble | -0.000046 | 0.040508 |
| Random Forest (tuned) | -0.000080 | 0.040508 |
| Linear Regression | -0.000082 | 0.040509 |
| Ridge Regression | -0.000085 | 0.040509 |

**Interpretation:** The models do not meaningfully outperform predicting the average conversion rate. The RMSE is approximately equal to the target's standard deviation, and held-out R² is effectively zero.

### Permutation Test

| Diagnostic | Result |
|---|---:|
| Real-label R² | -0.002757 |
| Shuffled-label mean R² | -0.002685 |
| Shuffled-label R² range | -0.004217 to -0.002029 |
| Empirical permutation p-value | 0.8333 |

The real-label result is not better than the shuffled-label results. This provides no evidence of useful predictive signal in the available features under this diagnostic.

> **Important conclusion:** The project does not achieve an R² above 0.85. The result is reported transparently rather than using target leakage or an invalid evaluation approach to manufacture a high score. The current dataset is more useful for campaign and ROI analysis than for forecasting conversion rates.

## 💡 Business Recommendations

1. **Review Pinterest budget allocation:** Investigate why Pinterest campaigns have substantially lower ROI and validate performance before maintaining the same allocation.
2. **Prioritize channel efficiency:** Compare ROI, CTR, engagement, and campaign volume when making allocation decisions.
3. **Avoid over-optimizing tiny conversion differences:** Focus on effects that are both statistically credible and commercially meaningful.
4. **Collect richer campaign-level data:** Potentially useful additional variables include creative format, ad copy, call to action, landing-page quality, offer or discount, audience history, bid strategy, device, and placement.
5. **Use predictive models only after validation:** A future model should demonstrate meaningful held-out performance and beat an appropriate shuffled-label baseline before being used for forecasting.

## 📂 Repository Structure

```text
Social_Media_Advertising_Campaign_Analysis/
│
├── dataset/
│   ├── socialmedia1.xlsx
│   ├── socialmedia2.xlsx
│   └── hj
│
├── SMA_overview.png
├── SocialMedia_Advertising_campaign.ipynb
├── SocialMedia_Advertising_pptx.pptx
├── README.md
└── LICENSE
```

### Repository Contents

- **`dataset/`** – Contains the two Excel dataset files: `socialmedia1.xlsx` and `socialmedia2.xlsx`.
- **`SMA_overview.png`** – Project preview image displayed at the end of this README.
- **`SocialMedia_Advertising_campaign.ipynb`** – Jupyter Notebook containing data cleaning, exploratory analysis, statistical testing, ROI analysis, campaign segmentation, predictive modelling, and evaluation.
- **`SocialMedia_Advertising_pptx.pptx`** – Project presentation.
- **`README.md`** – Project documentation.
- **`LICENSE`** – Repository license.

## ▶️ How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/Skuiri787/Social_Media_Advertising_Campaign_Analysis.git
cd Social_Media_Advertising_Campaign_Analysis
```

### 2. Install dependencies

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn xgboost jupyter
```

### 3. Add the dataset

Place `Socialmedia.csv` in the project root, alongside the notebook.

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `SocialMedia_Advertising_campaign.ipynb` and run all cells.

> Some model-tuning and ensemble steps may take additional time because the dataset contains 300,000 records. The notebook uses a fixed random seed (`42`) for reproducibility.

## 📚 References

- Pedregosa et al. (2011). *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research.
- Chen and Guestrin (2016). *XGBoost: A Scalable Tree Boosting System*. KDD.
- Virtanen et al. (2020). *SciPy 1.0: Fundamental Algorithms for Scientific Computing in Python*. Nature Methods.
- McKinney (2010). *Data Structures for Statistical Computing in Python*.
- Hunter (2007). *Matplotlib: A 2D Graphics Environment*.

## 👨‍💻 Author

**Shubham Prasad Kuiri**

- GitHub: [@Skuiri787](https://github.com/Skuiri787)
- LinkedIn: [Shubham Prasad Kuiri](https://www.linkedin.com/in/shubham-prasad-kuiri-640705194/)
- Kaggle: [shubhamprasadkuiri](https://www.kaggle.com/shubhamprasadkuiri)
- LeetCode: [Shubham Kuiri](https://leetcode.com/u/Shubham_kuiri/)

---

<div align="center">

---

## 🖼️ Project Preview

![Project Preview](SMA_overview.png)

**If you find this project useful, consider giving the repository a ⭐**

