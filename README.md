# 🚗 EDA: US Accidents Analysis

This project is an **Exploratory Data Analysis (EDA)** of the [US Accidents Dataset (2016–2023)](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents) available on Kaggle. 
The dataset contains ~7.9 million accident records across the United States, collected from multiple sources such as traffic APIs, sensors, and government agencies.  

## 📌 Project Overview
The goal of this project is to **understand accident patterns** in the US and derive insights such as:
- Which states experience the most accidents?
- What time of day is riskiest?
- How does weather affect accidents?

## 🛠️ Steps Performed
1. **Data Loading**  
   - Used `pandas` with chunking (100k rows per chunk) to handle the 2.85 GB dataset.  
   - For analysis, a sample of **600k rows** was used due to hardware limitations.

2. **Data Cleaning**  
   - Handled missing values  
   - Selected relevant columns  
   - Converted date/time columns
  
3. **Exploratory Data Analysis**  
   - Univariate Analysis → distributions of severity, weather, state, etc.  
   - Bivariate Analysis → severity vs wind speed, time of day vs accidents  
   - Outlier removal & filtering

4. **Visualization**
   - Matplotlib & Seaborn for plots


