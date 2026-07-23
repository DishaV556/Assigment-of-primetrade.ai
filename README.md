# 📊 Bitcoin Market Sentiment vs Trader Performance Analysis

## 📌 Project Overview

This project analyzes the relationship between **Bitcoin Market Sentiment (Fear & Greed Index)** and **Hyperliquid traders' performance**. By combining historical trading data with the Fear & Greed Index, the analysis identifies how different market emotions influence trading behavior, profitability, and risk-taking.

The project demonstrates the complete Data Analytics workflow, including data cleaning, preprocessing, exploratory data analysis (EDA), visualization, and business recommendations.

---

## 🎯 Objective

The primary objective of this project is to:

- Analyze trader performance under different market sentiments.
- Study how Fear & Greed affect profitability and trading decisions.
- Identify profitable trading patterns.
- Generate actionable insights for traders and investors.
- Present findings through professional visualizations and business recommendations.

---

## 📂 Dataset

### 1. Historical Trader Data
Contains detailed records of Hyperliquid traders, including:
Note-the dataset is very larger so cannot be added so the link is here https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing
- Account
- Coin
- Execution Price
- Trade Size
- Buy/Sell Side
- Direction (Long/Short)
- Closed Profit & Loss (PnL)
- Trading Fees
- Timestamp

### 2. Bitcoin Fear & Greed Index
Contains daily Bitcoin market sentiment:

- Date
- Fear & Greed Score (0–100)
- Sentiment Classification
  - Extreme Fear
  - Fear
  - Neutral
  - Greed
  - Extreme Greed

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📊 Project Workflow

### 1. Data Loading
- Import datasets
- Inspect dataset structure

### 2. Data Cleaning
- Handle missing values
- Remove duplicates
- Convert timestamps
- Standardize date formats

### 3. Data Integration
- Merge trader data with Fear & Greed Index using the date field

### 4. Exploratory Data Analysis (EDA)
- Market sentiment distribution
- Profitability analysis
- Coin-wise analysis
- Trader performance
- Buy vs Sell analysis
- Long vs Short analysis
- Time-based analysis
- Trading volume analysis

### 5. Visualization
- Bar Charts
- Line Charts
- Histograms
- Box Plots
- Heatmaps
- Scatter Plots

### 6. Business Insights
Generate meaningful insights based on trader performance under different market conditions.

---

## 📈 Key Analysis Performed

- Total Trading Activity
- Average Profit by Sentiment
- Total Profit by Sentiment
- Win Rate Analysis
- Coin-wise Profitability
- Top Performing Traders
- Worst Performing Traders
- Buy vs Sell Performance
- Long vs Short Performance
- Trade Size Distribution
- Trading Fee Analysis
- Hourly Trading Activity
- Daily Trading Trends

---

## 📁 Project Structure

```
Bitcoin-Market-Sentiment-Analysis/
│
├── data/
│   ├── historical_data.csv
│   └── fear_greed_index.csv
│
├── notebook.ipynb
├── README.md
├── requirements.txt
└── report.pdf
```

---

## ▶️ How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/Bitcoin-Market-Sentiment-Analysis.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
notebook.ipynb
```

---

## 📌 Business Insights

This analysis helps answer questions such as:

- Do traders perform better during Greed or Fear?
- Which market condition produces the highest profits?
- How does sentiment influence trading behavior?
- Which cryptocurrencies perform consistently well?
- How does trade direction affect profitability?

---

## 💡 Recommendations

- Use the Fear & Greed Index as a supporting indicator before entering trades.
- Apply stricter risk management during Extreme Fear periods.
- Monitor leverage usage during high-volatility market conditions.
- Focus on high-performing trading strategies identified through analysis.
- Combine sentiment analysis with technical indicators for better decision-making.

---

## 🚀 Future Enhancements

- Build an interactive Streamlit dashboard
- Predict trader profitability using Machine Learning
- Real-time Fear & Greed API integration
- Interactive Plotly visualizations
- Automated daily sentiment report

---

## 👨‍💻 Author

**Disha Vishwakarma**

Aspiring Data Scientist | Data Analyst | AI/ML Enthusiast

---

## 📜 License

This project is created for educational and recruitment assessment purposes.
