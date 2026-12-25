Student Performance Analysis
An exploratory data analysis (EDA) project investigating the relationships between students' academic performance, study habits, attendance, motivation, and educational environment using Python.
Project objectives
- Understand the distribution of exam scores and identify unusual observations.
- Investigate relationships between academic and lifestyle factors and exam performance.
- Compare performance across student groups.
- Engineer meaningful study-hour categories and communicate evidence-based findings.
Technologies used
Python · NumPy · Pandas · Matplotlib · Seaborn · Jupyter Notebook
Dataset
Source: Student Performance Factors — Kaggle

The original dataset contains 6,607 records and 20 columns, including 7 numerical and 13 categorical variables. Exam_Score is the main outcome variable.
Feature	Description
Hours_Studied	Time spent studying
Attendance	Attendance percentage
Previous_Scores	Previous academic scores
Sleep_Hours	Hours of sleep
Motivation_Level	Low, Medium or High motivation
Tutoring_Sessions	Number of tutoring sessions
Parental_Involvement	Level of parental involvement
Teacher_Quality	Reported teacher quality
Exam_Score	Final exam score
Other attributes include internet access, family income, physical activity, school type, peer influence, and access to resources.
Methodology
1. Data understanding: Inspected dataset dimensions, data types, descriptive statistics, samples and unique categories.
2. Data cleaning: Calculated missing-value percentages, removed incomplete rows using dropna(), checked duplicates and applied range checks to selected numerical features.
3. Outlier detection: Applied the interquartile range (IQR) method to exam scores, identifying 103 outlier records. These were retained rather than automatically discarded.
4. Exploratory data analysis: Performed univariate, bivariate and multivariate analysis using statistical summaries and visualizations.
5. Feature engineering: Created Study_Category using pd.cut() and compared average scores across study-hour groups.
6. Export: Saved the processed dataset and visualizations.
Analysis and results
1. Missing values
Column	Missing values	Percentage
Teacher_Quality	78	1.18%
Parental_Education_Level	90	1.36%
Distance_from_Home	67	1.01%
Incomplete rows were removed because missingness was relatively limited. No duplicate rows were detected after this step. Potential bias introduced by removing incomplete records was not evaluated.

2. Exam score distribution
Statistic	Value
Mean	67.25
Median	67.00
Standard deviation	3.91
Skewness	1.67
Most scores are concentrated around the mid-to-high 60s. The distribution is positively (right) skewed, with a small number of unusually high scores.

3. Outlier detection
The IQR method identified 103 unusual exam-score records. High or low scores are not necessarily errors; valid exceptional performances should be preserved. A score of 101 requires separate validation against the dataset's scoring rules.

4. Study hours and exam performance
Study hours have a moderate positive Pearson correlation with exam scores (r = 0.445). Students who study more tend to achieve higher scores, although study time alone does not explain all variation in performance.

5. Motivation and exam performance
Motivation level	Average exam score
Low	66.76
Medium	67.34
High	67.74
The high-motivation group averages approximately 0.98 points more than the low-motivation group. However, the score distributions overlap substantially, suggesting a relatively small observed difference.

6. Multivariate analysis
The scatter plot compares study hours, exam scores and motivation simultaneously. The positive study-hours relationship is visible across motivation groups, while the groups overlap considerably.

7. Correlation analysis
Numerical feature	Correlation with exam score
Attendance	0.58
Hours_Studied	0.45
Previous_Scores	0.17
Tutoring_Sessions	0.16
Physical_Activity	0.025
Sleep_Hours	-0.017
Attendance has the strongest positive linear association among the numerical features examined, followed by study hours. Sleep and physical activity have near-zero linear correlations in this dataset; this does not rule out nonlinear or conditional relationships.

8. Feature engineering: study categories
Study category	Hours studied	Average exam score
Low	0–10	63.95
Medium	>10–20	66.19
High	>20–30	68.55
Very High	>30	71.02
Average exam scores increase consistently across study categories. The very-high study group scores approximately 7.07 points higher on average than the low study group.

Additional findings
Factor	Group comparison	Average scores
Internet access	Yes vs. No	67.31 vs. 66.55
Teacher quality	High vs. Low	67.68 vs. 66.78
Parental involvement	High vs. Low	68.11 vs. 66.38
These descriptive comparisons suggest that educational support and resource access may be relevant to student performance, but they do not isolate causal effects.
Key takeaways
- Attendance and study hours are the most strongly correlated numerical factors in this analysis.
- Higher study-hour categories consistently have higher average exam scores.
- Motivation, parental involvement, teacher quality and internet access show differences in group averages.
- Schools could investigate attendance support and effective study routines further before designing interventions.
Running the project locally
git clone https://github.com/meetsavaniya9-star/Student-Performance--Analysis.git
cd Student-Performance--Analysis
pip install numpy pandas matplotlib seaborn jupyter
jupyter notebook
Open Analysis.ipynb in its containing folder. Ensure StudentPerformanceFactors.csv is in the notebook's working directory. The notebook currently uses machine-specific Windows paths for exporting graphs and the cleaned CSV; update those paths to your local output directory before running all cells.
Limitations
- Correlation and group averages do not establish causation.
- The representativeness and scoring rules of the dataset have not been independently verified.
- One exam score of 101 remains in the analyzed data and requires validation.
- The effect of missing-value removal and unusual scores on the findings has not been tested.
- This project is descriptive EDA; no machine learning model has been trained or evaluated.
Future improvements
- Validate score ranges and perform sensitivity analysis with and without unusual records.
- Explore additional categorical features and interactions.
- Build and evaluate regression models using Scikit-learn with appropriate train/test separation.
- Deploy a validated prediction model through FastAPI and develop an interactive frontend.
Author
Meet Savaniya — GitHub
