# SCT_DS_002

📌 Project Overview
This project focuses on performing data cleaning and exploratory data analysis (EDA) on the Titanic dataset. The objective is to explore relationships between different variables and identify patterns and trends that influenced passenger survival.
The Titanic dataset is a classic dataset widely used for data analysis and machine learning practice.
📂 Dataset
Source: Kaggle – Titanic Dataset
Description: Contains information about passengers such as age, gender, ticket class, fare, and survival status.
Key Features:
Survived – Survival status (0 = No, 1 = Yes)
Pclass – Passenger class
Sex – Gender
Age – Age of passenger
SibSp – Number of siblings/spouses aboard
Parch – Number of parents/children aboard
Fare – Ticket fare
Embarked – Port of embarkation
🧹 Data Cleaning Steps
The following data preprocessing steps were performed:
Handled missing values:
Filled missing Age values using the median
Filled missing Embarked values using the mode
Removed unnecessary column:
Dropped Cabin due to excessive missing values
Checked and handled duplicate records
Converted categorical variables into appropriate formats
These steps ensured the dataset was clean and ready for analysis.
🔍 Exploratory Data Analysis (EDA)
EDA was conducted to understand the structure of the data and identify patterns related to survival.
Analysis Performed:
Survival distribution analysis
Survival rate comparison by gender
Survival rate comparison by passenger class
Age distribution of passengers
Relationship between fare and survival
Visualizations Used:
Count plots
Histograms
Box plots
📈 Key Insights
Female passengers had a significantly higher survival rate than males
Passengers in 1st class had higher chances of survival compared to 3rd class
Children showed better survival rates than adults
Higher ticket fare was associated with higher survival probability
🛠️ Tools & Technologies
Python
Pandas
Matplotlib
Seaborn
Jupyter Notebook
✅ Conclusion
Exploratory Data Analysis revealed that gender, passenger class, and fare played a crucial role in survival outcomes. These findings provide valuable insights into how socio-economic factors influenced survival during the Titanic disaster.
