# Capstone Project: Product Launch Analysis for E-commerce

## Project Overview
This project involves an end-to-end analysis of a product launch for an e-commerce company. The goal was to understand factors driving launch success, optimize marketing spend, and predict sales performance to support business decision-making.

## Business Problem
The company planned to launch a new product category and needed insights into:
- Which marketing channels perform best
- Customer segments most likely to convert
- Regional differences impacting returns and sales
- Predicting the likelihood of a successful launch

## Dataset
The dataset contains 10,000+ records representing product launches with features such as:
- Product ID, Launch Date, Product Category
- Marketing Channel, Campaign Spend
- Sales Volume, Customer ID and Segment
- Region, Customer Feedback Scores
- Return Rates

## Tools & Technologies
- Python (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)
- SQL (Data extraction and manipulation)
- Power BI (Dashboard visualization)
- Jupyter Notebooks (Exploratory Data Analysis and Modeling)

## Project Pipeline
1. **Business Understanding**: Defined objectives, KPIs, and hypotheses
2. **Data Collection & Cleaning**: Loaded data, handled missing values, formatted date fields, and removed duplicates
3. **Exploratory Data Analysis (EDA)**: Visualized distributions, customer segment performance, marketing channel effectiveness, and correlation analysis
4. **Predictive Modeling**: Built classification models (Logistic Regression, Random Forest) to predict launch success, performed hyperparameter tuning
5. **Dashboard & Reporting**: Created Power BI dashboards to present actionable insights to stakeholders

## Key Insights
- Social media campaigns drive highest average sales
- VIP customers generate the most revenue with lower return rates
- Regional variations affect return rates and sales performance
- Campaign spend positively correlates with sales but with diminishing returns beyond a threshold
- Customer satisfaction strongly impacts product return rates

## How to Run the Code
1. Clone the repository
2. Open Jupyter notebooks in the `/notebooks` folder
3. Ensure required libraries are installed (`pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`)
4. Run notebooks sequentially to reproduce analysis and modeling results
5. Dataset is located in the `/data` folder

## Repository Structure
