# ETF Sentiment and Crowdedness Factor Performance Analysis (2005–2024)

This project investigates whether behavioral signals derived from public ETF data—specifically **sentiment shocks** and **crowdedness intensity**—can predict future sector ETF returns. Using monthly data from the **11 Sector SPDR ETFs** from 2005 to 2024, we build long-only, short-only, and long–short portfolios and test whether these signals generate alpha after controlling for the **Fama–French factors**.

Despite intuitive behavioral foundations, results show that **ETF-level sentiment and crowdedness signals do not produce robust long–short premia**, especially out-of-sample. This study provides a detailed look into why ETF-level anomalies break down and what structural mechanisms within ETFs may be responsible.

---

## Key Objectives
- Construct sentiment and crowdedness factors using only **public ETF price and volume data**  
- Evaluate **long-only**, **short-only**, and **long–short** portfolio performance  
- Test predictive power under multiple horizons (1m, 2m, 3m)  
- Run **CAPM, Fama–French 3-Factor, and 5-Factor + Momentum** regressions  
- Compare **training vs. testing periods** to evaluate out-of-sample robustness  
- Diagnose failure modes and structural limits of ETF-based behavioral signals  

---

## Core Findings

### **1. Weak Full-Sample Performance**
- Sentiment LS annualized return: **~0.7%**, Sharpe **~0.07**
- Crowdedness LS annualized return: **~–2.5%**, Sharpe **~–0.25**

### **2. No Generalization Out-of-Sample**
Sentiment LS:
- +1.75% (2005–2014) → **–2.21% (2015–2024)**  
Crowdedness LS:
- Negative in both periods

### **3. Zero Significant Alpha**
Across all factor models:
- Alphas **not significant (t < 2)**
- Adjusted R² **very low (2–8%)**

### **4. Individual Legs Work, Long–Short Does Not**
- Long-only and short-only legs sometimes show **positive alpha**
- But they move together → long–short spreads collapse

### **5. Structural Explanation**
- High co-movement across ETFs  
- Price-pressure reversals too short-lived (intraday/daily)  
- Sector ETFs dominated by institutional hedging, not behavioral flows  
- ETF creation/redemption arbitrage corrects mispricing quickly  

**Result:**  
ETF-level behavioral signals contain *information*, but the market microstructure prevents this information from converting into long–short alpha.

