# 📉 Algorithmic Financial Agent: The "Golden Cross" Detector

## 📋 Executive Summary
This project implements an **autonomous financial analysis agent** designed to identify high-momentum market trends. By automating the calculation of technical indicators on live data, the agent removes emotional bias and provides instant, data-driven signals for stocks and crypto.

## 🧠 The "Intelligence" (Logic & Strategy)
The agent utilizes **Rule-Based Deterministic AI** to execute the **Golden Cross Strategy**. It fetches real-time data using the `yfinance` API and calculates two key moving averages:

* **BUY Signal (Golden Cross):** When the short-term trend (50-Day Green Line) crosses *above* the long-term baseline (200-Day Red Line). This indicates building bullish momentum.
* **SELL Signal (Death Cross):** When the 50-Day crosses *below* the 200-Day.

## 📊 Real-World Agent Analysis
Below are examples of the agent analyzing live markets (December 2025).

### Case Study 1: Nvidia (NVDA)
The agent detected a strong **Golden Cross**, signaling a continued BUY trend as momentum outpaces historical averages.
![Nvidia Analysis Chart](nvda_chart.png)

### Case Study 2: Bitcoin (BTC-USD)
The agent applied the same logic to the volatile crypto market, providing a clear trend analysis amidst the noise.
![Bitcoin Analysis Chart](btc_chart.png)

## 🛠️ Technical Stack
* **Python**: Core logic.
* **yfinance**: Live market data ingestion.
* **Pandas**: Vectorized data manipulation and moving average calculations.
* **Matplotlib**: Trend visualization.