# IBM-SpaceX-Capstone-Project

## Project Overview
This project is part of the IBM Data Science Professional Certificate Capstone. The goal is to predict if the first stage of the SpaceX Falcon 9 rocket will land successfully. This is critical because SpaceX can reuse the first stage, reducing launch costs to approximately $62 million compared to over $165 million for other providers.

## Methodology
- **Data Collection:** Utilized SpaceX REST API and Web Scraping from Wikipedia.
- **Data Wrangling:** Cleaned data and created a binary landing outcome column (1 = Success, 0 = Failure).
- **Exploratory Data Analysis (EDA):** Analyzed trends using SQL and Pandas visualization (Scatter plots, Bar charts).
- **Interactive Analytics:** Built a Plotly Dash dashboard and Folium maps to visualize launch site locations and success rates.
- **Predictive Modeling:** Built and tuned classification models including Logistic Regression, SVM, Decision Tree, and KNN.

## Key Findings
- **Launch Site:** KSC LC-39A has the highest success count among all sites.
- **Payload:** Success rates improve significantly for payloads between 2,000kg and 5,000kg.
- **Model Performance:** All models performed similarly after tuning, with the Decision Tree/KNN models providing high accuracy in predicting landing outcomes.

## Repository Contents
- `SpaceX_API_Data_Collection.ipynb`: API data retrieval.
- `SpaceX_Web_Scraping.ipynb`: Scraping launch records.
- `SpaceX_EDA_SQL.ipynb`: SQL-based data exploration.
- `spacex-dash-app.py`: Interactive Plotly Dash script.
- `SpaceX_Machine_Learning_Prediction.ipynb`: Final classification models.
