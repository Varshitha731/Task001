# Task001
Ckeaning the data using pandas,matplotlib,seaborn
Titanic Dataset Preprocessing 
This project performs data preprocessing on the Titanic Dataset to make it suitable for machine learning tasks. The dataset contains information about Titanic passengers such as age, gender, fare, passenger class, and survival status.
Objectives
Explore the dataset and understand its structure.
Handle missing values.
Convert categorical data into numerical form.
Normalize/standardize numerical features.
Detect and remove outliers.
Generate a clean dataset ready for machine learning.
Dataset
Dataset Name: Titanic Dataset
Features:
PassengerId
Survived
Pclass
Name
Sex
Age
SibSp
Parch
Ticket
Fare
Cabin
Embarked
Preprocessing Steps
1. Data Exploration
Loaded the dataset using Pandas.
Examined dataset shape, columns, data types, and summary statistics.
Identified missing values.
2. Handling Missing Values
Filled missing values in Age using the median.
Filled missing values in Embarked using the mode.
Removed the Cabin column due to excessive missing values.
3. Data Encoding
Converted the Sex column into numerical values using Label Encoding.
Converted the Embarked column using One-Hot Encoding.
Removed unnecessary columns such as PassengerId, Name, and Ticket.
4. Feature Scaling
Applied Standardization to numerical columns:
Age
Fare
SibSp
Parch
5. Outlier Detection and Removal
Visualized outliers using boxplots.
Removed outliers using the Interquartile Range (IQR) method.
Generated Files
Titanic_Raw.csv
Contains the original dataset without modifications.
Titanic_Cleaned.csv
Contains the processed dataset after:
Missing value treatment
Encoding
Outlier removal
Feature scaling
Tools and Libraries Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Outcome

