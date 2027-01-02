# NVIDIA Stock Market Analysis and Machine Learning

## Project Overview

This project focuses on analysing NVIDIA Corporation's historical stock market data and developing machine learning models to study stock price trends and predict next-day market movements.

The project uses Python-based data analysis and machine learning techniques to understand historical stock behaviour, identify patterns and evaluate prediction models.

## Project Objectives

- Load and inspect historical NVIDIA stock data.
- Clean and preprocess financial data.
- Perform exploratory data analysis (EDA).
- Calculate daily returns and technical indicators.
- Analyse stock price trends and trading volume.
- Develop machine learning models for price prediction and movement classification.
- Evaluate model performance against simple baseline predictions.

## Dataset Information

- **Company:** NVIDIA Corporation
- **Period:** January 1999 – August 2024
- **Total Records:** 6,442 trading days
- **Original Features:** 8
- **Data Frequency:** Daily
- **Currency:** USD

### Original Dataset Columns

| Column | Description |
|---|---|
| Date | Trading date |
| Open | Opening stock price |
| High | Highest price during the day |
| Low | Lowest price during the day |
| Close | Closing stock price |
| Volume | Number of shares traded |
| Dividends | Dividend amount |
| Stock Splits | Stock split information |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab
- Git and GitHub

## Project Structure

```text
NVIDIA-Stock-ML-Analysis/
│
├── charts/
│   └── NVIDIA_Moving_Averages.png
│
├── data/
│   ├── NVidia_stock_history.csv
│   ├── NVIDIA_Cleaned.csv
│   ├── NVIDIA_Feature_Engineered.csv
│   └── stock_clean.csv
│
├── models/
│
├── notebooks/
│   ├── 01_Environment_Setup.ipynb
│   ├── 02_Dataset_Inspection.ipynb
│   ├── 03_Data_Cleaning_and_Preprocessing.ipynb
│   ├── 04_Feature_Engineering_and_Technical_Indicators.ipynb
│   └── 05_Exploratory_Data_Analysis.ipynb
│
└── report/
```

## Work Completed

### Level 1 – Data Loading, Cleaning and Basic EDA

- Environment setup and project organisation.
- Dataset loading and inspection.
- Date conversion and data quality checks.
- Feature engineering and technical indicators.
- Initial exploratory data analysis with 10 key questions.

### Engineered Features

- Year
- Month
- Weekday
- Daily Return (%)
- Day Range
- 20-Day Moving Average
- 50-Day Moving Average
- 200-Day Moving Average

## Key Initial Findings

- Highest closing price: $135.58 on June 18, 2024.
- Lowest closing price: approximately $0.0313 on April 26, 1999.
- Average daily trading volume: approximately 605.28 million shares.
- Total trading days analysed: 6,442.
- Six stock split dates identified.

## Future Work

- Yearly stock performance analysis.
- Pivot tables and correlation analysis.
- Advanced financial visualisations.
- Next-day closing price prediction.
- Stock movement classification.
- Linear Regression, Logistic Regression, Decision Tree and Random Forest models.
- Model evaluation and comparison.
- Final machine learning report.

## Disclaimer

This is a learning project. Past prices cannot reliably predict future prices. It is not financial advice.

## Project Status

Level 1 – Data Loading, Cleaning and Basic EDA: Completed.

Further levels will be added as the project progresses.
