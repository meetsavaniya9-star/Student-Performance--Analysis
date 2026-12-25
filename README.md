# Student Performance Analysis

## Project Overview

This project explores the factors associated with students'
academic performance using Exploratory Data Analysis (EDA).

The primary goal is to understand how study habits, attendance,
sleep hours, previous academic performance and other factors
relate to examination scores.

## Objectives

- Understand the distribution of student examination scores.
- Identify factors associated with academic performance.
- Analyze the relationship between study hours and exam scores.
- Investigate the impact of attendance on academic performance.
- Detect missing values, duplicate records and outliers.
- Discover meaningful patterns through data visualization.

## Dataset

Dataset Name: Student Performance Factors

- Total Rows: [Enter number of rows]
- Total Columns: [Enter number of columns]
- Target Variable: Exam_Score
- Dataset Source: [Add original dataset link]

### Important Features

| Feature | Description |
|---------|-------------|
| Hours_Studied | Number of hours spent studying |
| Attendance | Percentage of classes attended |
| Sleep_Hours | Average daily sleep duration |
| Previous_Scores | Previous examination scores |
| Motivation_Level | Student motivation level |
| Exam_Score | Final examination score |

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
StudentPerformanceAnalysis/
├── Visualizations/
├── Analysis.ipynb
├── StudentPerformanceFactors.csv
├── Cleaned_Data.csv
├── requirements.txt
└── .gitignore
```

## Data Cleaning and Preprocessing

- Inspected dataset structure and data types.
- Identified missing values.
- Checked for duplicate records.
- Separated numerical and categorical features.
- Detected outliers using the IQR method.
- Exported the cleaned dataset.

## Exploratory Data Analysis

### 1. Univariate Analysis

- Exam score distribution
- Numerical feature distributions
- Categorical feature frequencies
- Outlier detection

### 2. Bivariate Analysis

- Hours studied vs exam score
- Attendance vs exam score
- Sleep hours vs exam score
- Previous scores vs exam score

### 3. Multivariate Analysis

- Correlation between numerical features
- Relationship between multiple academic factors
- Comparison of student performance across categories

## Data Visualizations

### Exam Score Distribution

![Exam Score Distribution](StudentPerformanceAnalysis/Visualizations/ExamScoreDistribution.png)

### Missing Value Analysis

![Missing Values](StudentPerformanceAnalysis/Visualizations/MissingValues.png)

### Outlier Detection

![Outliers](StudentPerformanceAnalysis/Visualizations/Outliers.png)

### Study Category vs Exam Score

![Study Category](StudentPerformanceAnalysis/Visualizations/StudyCategoryVsExamScore.png)

## Key Insights

- [Enter your finding about study hours.]
- [Enter your finding about attendance.]
- [Enter your finding about sleep hours.]
- [Enter the strongest correlation with exam scores.]
- [Enter your observations about outliers.]

## How to Run This Project

1. Clone the repository.

```bash
git clone https://github.com/meetsavaniya9-star/Student-Performance--Analysis.git
```

2. Navigate to the project directory.

```bash
cd Student-Performance--Analysis
cd StudentPerformanceAnalysis
```

3. Install the required dependencies.

```bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook.

```bash
jupyter notebook
```

5. Open Analysis.ipynb and execute the cells.

## Future Improvements

- Perform feature engineering.
- Build a machine learning model to predict examination scores.
- Compare multiple regression algorithms.
- Evaluate models using MAE, RMSE and R².
- Deploy the trained model using FastAPI.

## Conclusion

This project demonstrates the application of data cleaning,
exploratory data analysis, statistical analysis and data
visualization to understand student academic performance.

## Author

Meet Savaniya

Computer Engineering Student
Government Engineering College, Bhavnagar

GitHub: [meetsavaniya9-star](https://github.com/meetsavaniya9-star)
