# Heart Disease Data Analysis & Statistical Investigation

## 1. Project Overview

This project explores the UCI Heart Disease dataset to investigate patterns and statistical associations between patient characteristics and the presence of heart disease.

The analysis focuses on data cleaning, exploratory data analysis (EDA), statistical hypothesis testing, and interpretation of findings.

The project demonstrates practical Data Analyst skills using Python, Pandas, data visualization, and statistical methods.

## 2. Project Objectives

- Understand the structure and characteristics of the dataset.
- Identify and handle missing values and data quality issues.
- Explore distributions and patterns in numerical and categorical variables.
- Investigate relationships between patient characteristics and heart disease.
- Apply appropriate statistical hypothesis tests.
- Interpret statistical results using p-values and effect sizes.
- Communicate findings and acknowledge analytical limitations.

## 3. Dataset Information

**Dataset:** Heart Disease Dataset (Cleveland)

**Source:** UCI Machine Learning Repository

**Dataset URL:** https://archive.ics.uci.edu/dataset/45/heart+disease

The original dataset is included in `data/heart_disease.csv`, so the notebook can run from the repository without downloading the data again.

| Description | Value |
|---|---:|
| Original records | 303 |
| Features and target columns | 14 |
| Numerical variables | 5 |
| Categorical variables | 8 |
| Original target | `num` |

The original target variable `num` represents the presence and severity of heart disease, where:

- `0` = No heart disease
- `1–4` = Presence of heart disease at different levels

For binary analysis, a derived target variable named `heart_disease` was created:

- `0` = No Heart Disease
- `1` = Heart Disease Present

## 4. Tools & Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels

## 5. Data Cleaning & Preparation

The following data preparation activities were performed:

- Inspected dataset dimensions, data types, and column information.
- Checked missing values and duplicate records.
- Handled missing values in `ca` and `thal` using mode imputation.
- Verified categorical and numerical variable types.
- Investigated potential outliers using the Interquartile Range (IQR) method.
- Retained identified outliers because they were not automatically considered invalid observations.
- Created a binary target variable for additional statistical analysis.

After cleaning:

- Total records: 303
- Total columns: 14
- Missing values: 0
- Duplicate records: 0

## 6. Exploratory Data Analysis (EDA)

The EDA investigated the following areas:

### 6.1 Univariate Analysis

- Age distribution
- Gender distribution
- Numerical variable distributions
- Categorical variable frequencies
- Heart disease target distribution

### 6.2 Bivariate Analysis

- Numerical variables compared with heart disease status
- Categorical variables compared with heart disease status
- Correlation analysis
- Cross-tabulation and percentage distributions

### 6.3 Correlation Analysis

Spearman correlation was used to examine relationships between numerical variables and the original target variable `num`.

The strongest observed correlations were:

| Variable | Spearman Correlation |
|---|---:|
| oldpeak | 0.463 |
| thalach | -0.444 |
| age | 0.242 |
| trestbps | 0.137 |
| chol | 0.109 |

These results indicate associations, not causal relationships.

### 6.4 Visualization Gallery

The following selected visualizations summarize important patterns identified during the exploratory analysis.

**1. Heart Disease Target Distribution**

![Heart Disease Target Distribution](images/target_distribution.png)

**2. Patient Distribution by Age Group**

![Patient Distribution by Age Group](images/age_group_distribution.png)

**3. Numerical Variable Distributions**

![Numerical Variable Distributions](images/numerical_distributions.png)

**4. Numerical Variable Boxplots**

![Numerical Variable Boxplots](images/numerical_boxplots.png)

**5. Spearman Correlation Heatmap**

![Spearman Correlation Heatmap](images/spearman_correlation_heatmap.png)

**6. Chest Pain Type vs. Heart Disease**

![Chest Pain Type vs Heart Disease](images/chest_pain_vs_heart_disease.png)

**7. Age Group vs. Heart Disease**

![Age Group vs Heart Disease](images/age_group_vs_heart_disease.png)

**8. Exercise-Induced Angina vs. Heart Disease**

![Exercise-Induced Angina vs Heart Disease](images/exercise_angina_vs_heart_disease.png)

## 7. Statistical Analysis

Statistical hypothesis testing was conducted to investigate whether observed differences and associations were statistically significant.

### 7.1 Chi-Square Test of Independence

Used to examine associations between categorical variables and binary heart disease status.

Examples included:

- Chest pain type vs. heart disease
- Gender vs. heart disease
- Resting ECG vs. heart disease
- Exercise-induced angina vs. heart disease

Effect size was evaluated using Cramér's V.

Monte Carlo simulation was used for the Resting ECG comparison because of sparse expected cell frequencies.

### 7.2 Mann–Whitney U Test

Used to compare numerical variable distributions between patients with and without heart disease.

Variables examined:

- Age
- Resting blood pressure (`trestbps`)
- Cholesterol (`chol`)
- Maximum heart rate (`thalach`)
- ST depression (`oldpeak`)

### 7.3 Multiple Testing Correction

The Holm correction was applied to the five numerical comparisons to reduce the risk of false-positive findings from multiple hypothesis testing.

Effect sizes were also evaluated using rank-biserial correlation.

## 8. Key Findings

- The dataset contained 303 patient records, with 139 records classified as having heart disease and 164 classified as having no heart disease.
- `oldpeak` showed the strongest positive Spearman correlation with the original disease severity target.
- `thalach` showed a negative Spearman correlation with the original target.
- Age, maximum heart rate, and ST depression showed statistically significant group differences after Holm correction.
- Resting blood pressure and cholesterol did not show statistically significant group differences after Holm correction.
- Chest pain type showed a statistically significant association with binary heart disease status, with Cramér's V of approximately 0.52.
- Gender also showed a statistically significant association, with Cramér's V of approximately 0.27.
- Seven of the eight categorical comparisons were statistically significant in the initial analyses. These categorical results were not adjusted for multiple testing and should therefore be interpreted cautiously.

## 9. Healthcare Insights & Practical Applications

The findings suggest that some patient characteristics and clinical measurements are associated with heart disease status in this dataset.

Potential analytical applications include:

- Supporting exploratory healthcare data analysis.
- Identifying variables that may deserve further investigation.
- Generating hypotheses for future research.
- Informing the design of more comprehensive predictive studies.

These findings are statistical observations from a limited dataset. They are not medical diagnoses or clinical recommendations.

## 10. Limitations & Recommendations

### Limitations

- The dataset contains only 303 records.
- The analysis uses a limited set of patient characteristics.
- Mode imputation may introduce bias.
- Outliers were retained, although some may represent unusual observations.
- Statistical associations do not establish causation.
- The categorical hypothesis tests were not adjusted for multiple comparisons.
- The dataset may not represent broader or more diverse populations.

### Future Improvements

- Apply multiple-testing correction to categorical comparisons.
- Conduct multivariable statistical analysis.
- Explore machine learning models with appropriate validation.
- Evaluate model performance using suitable classification metrics.
- Validate findings using larger and more diverse datasets.
- Develop an interactive healthcare analytics dashboard.

## 11. Project Structure

```text
Heart Disease Dataset/
│
├── data/
│   └── heart_disease.csv
│
├── notebooks/
│   └── Heart Disease Dataset.ipynb
│
├── images/
│   ├── target_distribution.png
│   ├── age_group_distribution.png
│   ├── numerical_distributions.png
│   ├── numerical_boxplots.png
│   ├── spearman_correlation_heatmap.png
│   ├── chest_pain_vs_heart_disease.png
│   ├── age_group_vs_heart_disease.png
│   └── exercise_angina_vs_heart_disease.png
│
├── .gitignore
├── requirements.txt
└── README.md
```

## 12. Installation & Usage

### Step 1: Clone the Repository

```bash
git clone https://github.com/jamesarthur1-a11y/Healthcare-Data-Analysis.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Healthcare-Data-Analysis
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4: Activate the Virtual Environment

Git Bash:

```bash
source .venv/Scripts/activate
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Launch JupyterLab

```bash
jupyter lab
```

Open `notebooks/Heart Disease Dataset.ipynb` and run the cells from top to bottom. The notebook reads the dataset from `data/heart_disease.csv` using a relative path, so keep the repository folder structure unchanged.

## 13. Author

**Data Analysis Portfolio Project**

This project was developed as part of a practical Data Analytics learning and portfolio development journey.

[GitHub Profile](https://github.com/jamesarthur1-a11y)

## 14. References

- UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/45/heart+disease
- Pandas Documentation: https://pandas.pydata.org/docs/
- SciPy Documentation: https://docs.scipy.org/doc/scipy/
- Seaborn Documentation: https://seaborn.pydata.org/
