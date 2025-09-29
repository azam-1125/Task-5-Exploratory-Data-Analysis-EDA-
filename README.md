# TASK 5: Exploratory Data Analysis (EDA) - Titanic Dataset

## 🎯 Objective

The primary objective of this task was to perform a comprehensive Exploratory Data Analysis (EDA) on the Titanic dataset to extract meaningful insights, identify patterns and anomalies, and prepare the data for subsequent modeling.

## 🛠️ Tools and Libraries

The analysis was performed using Python with the following libraries:
* **Pandas:** For data loading, cleaning, and manipulation.
* **Matplotlib:** For basic static visualization.
* **Seaborn:** For advanced statistical visualizations (e.g., heatmaps, boxplots, pairplots).
* **Jupyter Notebook:** The primary environment for executing and documenting the analysis.

## 📊 Dataset

* **Dataset:** TITANIC DATASET.

## 🚀 Methodology (EDA Steps)

The analysis followed a structured approach based on the task's mini-guide, combining statistical summaries with detailed visualization.

### 1. Initial Statistical Exploration 
* Used `.info()` to check data types and identify missing values (nulls).
* Used `.describe()` to obtain statistical summaries and check for potential outliers in numerical columns.
* Used `.value_counts()` to check the frequency distribution and identify class imbalance in categorical features.

### 2. Bivariate and Multivariate Analysis 
* Generated a **Correlation Heatmap** (`sns.heatmap()`) to visualize the linear relationships between all numerical features.

### 3. Detailed Visualizations 
* **Histograms** were plotted to analyze the distribution and skewness of individual numerical variables (Univariate Analysis).
* **Boxplots** were used to compare the distribution, median, and outliers of numerical data across categorical groups (e.g., 'Age' by 'Sex').
* **Scatterplots** were used to visualize the direct relationship between two numerical variables (Bivariate Analysis).

### 4. Interpretation and Reporting
* Wrote detailed **Observations** for each visual generated, focusing on specific data-driven facts.
* Compiled a high-level **Summary of Findings** to synthesize all observations into core, actionable conclusions.

## 💡 Key Findings & Conclusions

1. **Sex is the Dominant Predictive Factor** 🧍‍♀️:
   
*  **Finding**: The correlation checks (Heatmap) and comparison plots (Boxplots/Bar charts) show an overwhelming relationship between Sex and Survival.

*  **Actionable Insight**: The survival rate for females is drastically higher than for males. This feature is the most critical to use in any subsequent predictive model.

2. **Significant Data Quality Issues Exist** 🕵️:
   
* **Finding**: The df.info() check reveals major missing values in the Cabin column (often 75−80% nulls) and moderate missing values in Age.
* **Actionable Insight**: The Cabin column is likely unusable as is and should be dropped or heavily engineered (e.g., converted to a simple 'HasCabin' boolean feature). The Age column must be carefully imputed (e.g., using the median by 'Pclass' or 'Sex').

3. **Pclass vs. Fare relationship**:
   
* **Finding**:	There is a moderate-to-strong negative correlation (R≈−0.55) between 'Pclass' and 'Fare'. This confirms that as the Pclass number increases (from 1st to 3rd), the Fare reliably decreases.
* **Actionable Insight**:	Given the strong, interpretable relationship, 'Pclass' can be reliably used as a direct, non-numeric proxy for the passenger's economic status. Due to this correlation, you may consider if you need both 'Pclass' and 'Fare' in the final model (to avoid some multicollinearity) or how to combine them into a single, stronger feature.
### **Conlusions**:
1.  **Survival Factor:** The most significant predictor of survival was **Sex**, with females having a considerably higher survival rate than males.
2.  **Missing Data:** The **Cabin** column has a high volume of missing data, which requires feature engineering or imputation before use.
3.  **Fare Distribution:** The 'Fare' column is heavily **right-skewed**, indicating that the vast majority of passengers paid a low price, and a log transformation would be required for a linear model.
4.  **Family Size Correlation:** The 'SibSp' and 'Parch' features are highly correlated, suggesting the potential for **multicollinearity**; these features should be combined into a single 'FamilySize' feature.

## 📁 Deliverables

* **`Task_5_EDA.ipynb`:** The Jupyter Notebook containing all the executed Python code, visualizations, and observations.
