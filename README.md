![Python](https://img.shields.io/badge/Python-3.11-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

# 📈 BBNI Stock Analysis & Price Prediction

## Overview

This project focuses on the analysis and prediction of Bank Negara Indonesia (BBNI) stock prices using historical market data and Machine Learning techniques.

The project performs data preprocessing, exploratory data analysis (EDA), financial metric analysis, visualization, and predictive modeling to identify stock trends and forecast future closing prices.

The objective is to gain insights into BBNI stock performance and demonstrate the application of Data Science and Machine Learning in financial market analysis.

---

## Project Objectives

* Analyze historical stock price movements of BBNI.
* Explore relationships between market variables.
* Measure stock volatility and daily returns.
* Visualize important stock market indicators.
* Build a predictive model for stock price forecasting.
* Generate insights that support investment decision-making.

---

## Dashboard

![Dashboard](visuals/dashboard.png)


---

## Features

### Data Analysis

* Historical stock price exploration
* Descriptive statistical analysis
* Correlation analysis

### Financial Analysis

* Daily Return Analysis
* Volatility Analysis
* Moving Average Analysis (MA7 & MA30)

### Data Visualization

* Closing Price Trends
* Trading Volume Analysis
* Correlation Heatmap
* Daily Returns Distribution
* Volatility Charts
* Prediction Visualization

### Machine Learning

* Data preprocessing
* Feature selection
* Model training (Linear Regression)
* Price prediction
* Model serialization using joblib (.pkl)

---

## Dataset

The dataset contains historical stock market information for Bank Negara Indonesia (BBNI), retrieved from Yahoo Finance with the ticker `BBNI.JK`, covering the period from January 2025 to June 2026. It includes:

* Date
* Open Price
* High Price
* Low Price
* Close Price
* Trading Volume

---

## Workflow

```mermaid
flowchart TD
    A[Data Collection] --> B[Data Preprocessing]
    B --> C[Exploratory Data Analysis]
    C --> D[Feature Engineering]
    D --> E[Machine Learning Model]
    E --> F[Prediction]
    F --> G[Visualization & Insights]
```

---

## Visualizations

### Closing Price Trend

Shows historical closing price movements and market trends.

![Closing Price](visuals/closing_price.png)

---

### Trading Volume Analysis

Visualizes stock trading activity over time.

![Volume Analysis](visuals/close_volume.png)

---

### Correlation Heatmap

Displays relationships among numerical variables.

![Correlation Heatmap](visuals/correlation_heatmap.png)

---

### Daily Returns

Measures daily percentage changes in stock prices.

![Daily Returns](visuals/daily_returns.png)

---

### Moving Average Analysis

Helps identify long-term and short-term market trends.

![Moving Average](visuals/moving_average.png)

---

### Volatility Analysis

Measures fluctuations and market risk.

![Volatility](visuals/volatility.png)

---

### Stock Price Prediction

Comparison between actual and predicted stock prices.

![Prediction Chart](visuals/prediction_chart.png)

---

## Technologies Used

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* OpenPyXL
* Joblib
* Jupyter Notebook

### Development Tools

* Visual Studio Code
* Git
* GitHub

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/bbni-stock-analysis.git
```

Move to project directory:

```bash
cd bbni-stock-analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
main.ipynb
```

---

## Results

The Linear Regression model was evaluated using Mean Squared Error (MSE) and R² Score on the test set, with the following results:

* **MSE**: 1157.33
* **R² Score**: 0.9763

These results indicate that the model is able to explain approximately 97.6% of the variance in BBNI closing prices based on the selected features, suggesting a strong fit for this baseline approach.

Additional insights from this analysis include:

* Historical trends of BBNI stock prices.
* Trading volume behavior across different periods.
* Correlations among financial indicators.
* Market volatility patterns.

---

## Future Improvements

* Implement advanced forecasting models such as XGBoost and LSTM.
* Deploy the model as a web application using Streamlit.
* Integrate real-time stock market data.
* Add model performance comparison metrics across multiple algorithms.
* Create an interactive dashboard.

---

## Author

**Muhammad Vaarel Enrico**

Informatics Engineering Student

GitHub: https://github.com/RELL160

---

## License

This project is licensed under the MIT License.