# Quantitative Modeling of LQD Returns  
**Rates, Credit, and Equity Sentiment as Drivers of Investment-Grade Corporate Bond ETF Returns**

## 📌 Overview
This project investigates the key economic forces driving daily returns of **LQD (iShares iBoxx $ Investment Grade Corporate Bond ETF)**. Using **Yahoo Finance data** and **R**, we quantify the roles of:
- **Interest-rate risk (TLT)**  
- **Credit-spread risk (HYG)**  
- **Equity sentiment (SPY)**  

**Key finding:** LQD is a **hybrid asset** — co-moved by **rates (duration)** and **credit (spreads)**. Adding HYG to TLT lifts \(R^2\) from ~0.49 to ~0.74; SPY adds negligible incremental explanatory power once credit is included.

---

## 🎯 Objectives
1. **Interest-Rate Sensitivity:** How strongly do Treasury bonds (TLT) drive LQD?  
2. **Credit Risk Contribution:** Does HYG explain additional variation beyond rates?  
3. **Equity Spillovers:** Does SPY add incremental value once rates and credit are included?  
4. **Relative Importance:** Which factor dominates — rates or credit?  
5. **Model Robustness:** Are results stable across diagnostics and train–test validation?  

---

## 🧰 Tech Stack
- **Language:** R  
- **Packages:** `quantmod`, `tidyquant`, `zoo`, `Metrics`, `car`, `ggplot2`, `corrplot`  
- **Data:** Yahoo Finance (tickers: `LQD`, `TLT`, `HYG`, `SPY`)  

---
## 💬 Remarks and Economic Factors

### Remarks
- LQD is not driven by a single market force but reflects a **combination of interest-rate sensitivity and credit risk**.  
- While Treasuries (TLT) capture the baseline duration effect, they leave out the corporate risk premium.  
- High-yield bonds (HYG) fill this gap, nearly doubling explanatory power, which highlights the **dual exposure** of investment-grade bonds.  
- Adding equities (SPY) contributes little beyond HYG, showing that **credit already embeds much of equity market sentiment**.  
- The **two-factor model (TLT + HYG)** is the most parsimonious and economically intuitive.  

### Economic Factors
- **Interest Rates (TLT):** When Treasury yields rise, LQD falls due to duration effects. This makes rate risk a primary driver.  
- **Credit Spreads (HYG):** Tightening spreads (HYG up) boost LQD, while widening spreads drag it down. This is the second major driver.  
- **Equity Sentiment (SPY):** Reflects broad risk appetite. Statistically significant but redundant once credit spreads are controlled for.  
- **Relative Importance:** Coefficient magnitudes show that **credit risk (β ≈ 0.51)** is slightly stronger than **rate risk (β ≈ 0.39)**, meaning spread conditions dominate in daily variation.  
- **Practical Implication:** Investors and portfolio managers must track both **Treasury markets** and **high-yield credit markets** when analyzing LQD. Rates and spreads interact to define its performance.  

---

