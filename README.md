# Air Quality Prediction 

## 🌍 Air Quality Prediction Using Machine Learning
# 📌 Overview

This project focuses on predicting air quality levels using machine learning techniques. The goal is to analyze environmental sensor data, preprocess it, engineer relevant features, and build predictive models that estimate air pollution levels.
The project uses a real-world dataset from the UCI Machine Learning Repository and follows a complete end-to-end machine learning workflow, from data loading to model evaluation and presentation.

# 📊 Dataset

Source: UCI Machine Learning Repository

Dataset Name: Air Quality Dataset

Data Type: Multivariate time-series data

Description:
The dataset contains hourly averaged responses from air quality chemical sensors, along with meteorological variables such as temperature and humidity.

# Key Features Include:

CO, NO₂, NOx concentrations

Temperature (T)

Relative Humidity (RH)

Absolute Humidity (AH)

# 🛠️ Tools & Technologies

Programming Language : Python

Libraries: Pandas, NumPy

Data Visualization : Matplotlib, Seaborn

Machine Learning : Scikit-learn

Forecasting : fbprophet

IDE/Environment: Jupyter Notebook / VS Code

Data Source: UCI Machine Learning Repository

Presentation: Gamma (AI-based PPT creation)

## 🔄 Project Workflow / Steps
**1. Data Loading**

Loaded the dataset directly from the UCI Machine Learning Repository using Python.

Handled file encoding and separators properly.

**2. Data Understanding**

Load the dataset into a pandas DataFrame

Explore the data: 

View the first few rows using .head()

Check for missing values using .isnull().sum()

Display data types and statistics using .info() and .describe()


**3. Data Preprocessing**

Handle missing and invalid values:

Replace invalid or missing values (-200) with NaN

Use the column mean to fill missing values

Removed unnecessary columns

Convert Date and Time columns into a single datetime column. Ensure it follows the YYYY-MM-DD-HH:MM:SS format

**4. Feature Engineering**

Selected relevant features affecting air quality

Removed highly correlated or irrelevant variables

Prepared feature matrix and target variable

**5. Model Development**

Build a time-series forecasting model using fbprophet:

Rename the datatime column to ds and the target column to y

Train the model on ds and y

Predict furture air quality levels



## 📈 Dashboard / Visualization

Visualized pollutant trends and distributions

Correlation heatmaps to understand feature relationships

Model prediction vs actual value plots

Final insights summarized visually for stakeholders

## 🏆 Results

Successfully built a machine learning model to predict air quality levels

Random Forest model achieved the best performance among tested models

Feature engineering and preprocessing significantly improved accuracy

Clear insights into key factors affecting air pollution

## 📽️ Presentation

Created a professional project presentation using Gamma

Includes:

Problem statement

Dataset overview

Model workflow

Visual results

Key conclusions

## ▶️ How to Run the Project

**Clone the Repository**

git clone <repository-url>
cd air-quality-prediction


Install Required Libraries

pip install -r requirements.txt


**Run the Notebook**

Open Jupyter Notebook

Execute air_quality_prediction.ipynb

View Results

Model evaluation metrics will be displayed

Visualizations will be generated within the notebook

## 📌 Conclusion

This project demonstrates a complete machine learning pipeline for real-world environmental data. It highlights data preprocessing, feature engineering, model development, and clear communication of results—making it a strong portfolio project for data science and machine learning roles.
