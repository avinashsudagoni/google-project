Google Stock Prices (2015–2024) – Exploratory Data Analysis
This project performs Exploratory Data Analysis (EDA) on Google (GOOG/GOOGL) stock price data from 2015 to 2024 to understand historical trends, volatility, and patterns in price movements and trading volume.​

Project Overview
Analyze daily historical stock prices for Google between 2015 and 2024.​

Explore trends in opening, closing, high, low prices, and traded volume.​

Visualize long‑term price movement, volatility, and key events using Python data analysis and plotting libraries.​

This project is ideal as a data analytics portfolio piece, showcasing skills in EDA, data visualization, and financial data handling.​

Objectives
Understand how Google’s stock price evolved from 2015–2024.​

Identify trends, seasonality, and volatility in daily price and volume.​

Practice cleaning, transforming, and visualizing time‑series financial data.​

Dataset
Type: Daily historical stock price data for Google (e.g., Open, High, Low, Close, Adjusted Close, Volume).​

Period: 2015–2024.​

Source: Public market data provider (e.g., Yahoo Finance, Kaggle, or similar). Replace this line with your exact source link.​

If the raw data file is included in the repo, mention its filename here (for example: google_stock_2015_2024.csv) and basic structure (columns, number of rows).​

Tools and Technologies
Language: Python.​

Libraries (typical for this kind of notebook):

pandas and NumPy for data manipulation.​

Matplotlib and Seaborn/Plotly for visualizations.​

Jupyter Notebook for interactive analysis.​

Update this list to match exactly what you used in the notebook.

Exploratory Data Analysis Steps
The notebook walks through a typical end‑to‑end EDA workflow for stock prices:​

Data loading and initial inspection (head, tail, info, descriptive statistics).​

Data cleaning: handling missing values, date parsing, sorting by date, and type conversions.​

Feature understanding: explanation of Open, High, Low, Close, Adjusted Close, and Volume.​

Time‑series exploration:

Plotting closing price over time.

Plotting volume over time.

Comparing Open vs Close, High vs Low.​

Distribution and volatility analysis:

Daily returns and their distribution.

Rolling mean/rolling standard deviation (moving averages).​

Any additional insights or custom visualizations you created (for example: candlestick charts, monthly/annual aggregates, or event‑based analysis).​

Edit this list to match the exact steps and plots from your notebook.

Key Insights
Summarize the main findings from your analysis here, for example:​

Long‑term price trend (overall growth, major drawdowns, recovery phases).​

Periods of high volatility or unusual trading volume.​

Any seasonal or yearly patterns you observed.​

Write 3–5 short bullet points in your own words based on your notebook results.

How to Run the Notebook
Clone this repository.​

Create and activate a virtual environment (optional but recommended).​

Install dependencies (example):​

If you have a requirements.txt file:

pip install -r requirements.txt

Or manually install core libraries:

pip install numpy pandas matplotlib seaborn jupyter

Open the notebook:​

jupyter notebook "Google_Stock_Prices_-2015-2024-_EDA-2-2.ipynb"

Run all cells in order to reproduce the analysis and visualizations.​

Adjust the file name and dependency list to match your project.

Project Structure
Google_Stock_Prices_-2015-2024-_EDA-2-2.ipynb – main analysis notebook.​

data/ – folder for raw or processed data files (add or rename if you use this convention).​

README.md – project description and usage instructions.​

You can add more folders like images/ for plots or scripts/ if you later extract functions.​

Future Work
Possible extensions for this project:​

Add simple forecasting models for future stock prices (e.g., moving average forecast, ARIMA, or basic ML models).​

Compare Google’s performance with other tech stocks or market indices over the same period.​

Build an interactive dashboard (Streamlit, Power BI, or Tableau) for visual exploration.​

Acknowledgements
Thanks to the public financial data providers and open‑source Python ecosystem that make this type of analysis possible.​
