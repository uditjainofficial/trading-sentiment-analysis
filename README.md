# 📊 Trading Sentiment Analysis

## 🧠 Overview

This project analyzes the relationship between **Bitcoin market sentiment (Fear & Greed Index)** and **trader performance** using real trading data from Hyperliquid.

The goal is to uncover how market psychology influences profitability, risk-taking behavior, and trading consistency.

---

## 🎯 Objectives

* Analyze how sentiment impacts:

  * Profitability (PnL, ROI)
  * Win rate
  * Trader behavior
* Identify differences between:

  * Top-performing traders
  * Underperforming traders
* Extract actionable insights for smarter trading strategies

---

## 📁 Datasets Used

### 1. Bitcoin Fear & Greed Index

* Daily sentiment classification:

  * Extreme Fear
  * Fear
  * Neutral
  * Greed
  * Extreme Greed

### 2. Hyperliquid Trader Data

* Trade-level data including:

  * Account (Trader ID)
  * Execution price
  * Size (USD)
  * Side (Buy/Sell)
  * Timestamp
  * Closed PnL

---

## ⚙️ Methodology

### 🧹 Data Processing

* Converted timestamps (day-first format)
* Extracted trade dates
* Filtered **closed trades only** (`Closed PnL ≠ 0`)
* Merged with sentiment data using date alignment

---

### 🛠 Feature Engineering

* `is_profit` → Trade profitability flag
* `roi` → Return on investment
* `abs_pnl` → Profit magnitude

---

### 📊 Analysis Performed

#### 1. Sentiment vs Performance

* Avg PnL by sentiment
* Win rate by sentiment

#### 2. Trader Segmentation

* Aggregated metrics per trader:

  * Total PnL
  * Avg PnL
  * Win rate
  * Trade count

#### 3. Top vs Worst Traders ⭐

* Compared behavior of:

  * Top 10 traders
  * Worst 10 traders

#### 4. Sentiment Transition Analysis ⭐

* Studied transitions like:

  * Fear → Greed
  * Greed → Fear
* Found that **timing sentiment shifts can outperform static sentiment strategies**

---

## 📈 Key Insights

* **Extreme Greed delivers the highest profitability**, but also exposes weaker traders to large losses
* **Top traders remain consistent across all sentiment conditions**, indicating strong risk management
* **Worst traders lose heavily during Greed phases**, despite moderate win rates
* **Sentiment transitions provide stronger signals than static sentiment levels**

---

## 🧠 Behavioral Insights

* **Greed → Overconfidence bias**

  * Larger positions
  * Poor risk control

* **Fear → Risk aversion**

  * Smaller trades
  * Controlled losses

* Successful traders demonstrate **emotional discipline and consistency**

---

## 🚀 Strategy Recommendations

* Trade more actively during **Greed phases**, but control position sizing
* Avoid **over-leveraging in bullish markets**
* Use **sentiment transitions as signals**, not just sentiment levels
* Focus on **risk management and consistency**, not prediction

---

## ⚠️ Limitations

* ROI does not fully account for leverage
* Sentiment data is daily, while trades are intraday
* High-frequency traders may dominate total PnL rankings

---

## 🛠 Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib / Seaborn

---

## 📌 Conclusion

Market sentiment influences trading outcomes, but **success depends more on discipline and execution than market conditions**.

Top traders consistently outperform by maintaining structured strategies across all sentiment environments.

---

## 🔗 Author

**Udit Jain**

---

## ⭐ If you found this useful

Feel free to star the repo or connect with me!
