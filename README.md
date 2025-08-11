Titanic Dataset – Exploratory Data Analysis (EDA)
📌 Overview
This project performs Exploratory Data Analysis (EDA) on the Titanic dataset to uncover patterns, relationships, and trends that influenced passenger survival rates.
Using Python, Pandas, Matplotlib, and Seaborn, we explore both statistical summaries and visual insights.

🎯 Objectives
Understand the structure of the dataset.

Identify missing values and data types.

Visualize survival rates based on different passenger attributes.

Explore correlations between features.

Provide meaningful observations from the analysis.

🛠️ Tools & Libraries
Python

Pandas – Data manipulation

Matplotlib – Data visualization

Seaborn – Advanced statistical plotting

Jupyter Notebook – Interactive analysis

📂 Dataset
The dataset contains passenger information from the Titanic ship disaster.
Key columns:

Survived – Survival status (0 = No, 1 = Yes)

Pclass – Passenger class (1 = 1st, 2 = 2nd, 3 = 3rd)

Sex – Gender

Age – Age of passenger

Fare – Ticket price

Embarked – Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton)

📊 Steps Performed
Data Loading & Inspection

Used .info(), .describe(), .value_counts() to understand data.

Missing Value Analysis

Identified missing Age, Cabin, and Embarked values.

Statistical Summary

Explored distributions of numerical and categorical variables.

Visual Analysis

Pairplot to see relationships.

Heatmap for correlation.

Histograms for Age and Fare.

Boxplots to compare Fare and Age by survival/class.

Countplots for categorical distributions.

Observations

Women and children had higher survival rates.

First-class passengers were more likely to survive.

Higher fares correlated with survival.

Export

Notebook saved as .ipynb, .html, and .pdf.

📈 Key Insights
Gender Impact: Females had significantly higher survival rates.

Class Influence: Higher-class passengers survived more often.

Fare Effect: Higher fares generally indicated better survival chances.

Age Factor: Younger passengers tended to survive more.

