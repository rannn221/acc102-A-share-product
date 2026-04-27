# A-Share Baijiu Sector: Financial Performance Analysis (2020–2025)

**ACC102 Mini Assignment · Track 2 — GitHub Data Analysis Project**  
**Student ID**:2469779
**Student Name**:Linran Sheng

---

## 1. Problem & User

This project asks: **How have the three leading A-share baijiu companies performed in terms of price return, risk, and correlation over the past five years?**

Target user: finance students and entry-level analysts who want a reproducible, no-setup overview of blue-chip consumer sector performance on the A-share market.

---

## 2. Data

| Item | Detail |
|------|--------|
| Source | AKShare (`stock_zh_a_hist`), pulling from Eastmoney|
| Tickers | 600519 Kweichow Moutai · 000858 Wuliangye · 002304 Yanghe Brewery |
| Frequency | Monthly, backward-adjusted|
| Period | January 2020 – March 2025 |
| Access date | April 2026 |

No API key or account required. AKShare is a free, open-source Python library sourcing from domestic Chinese financial platforms.

---

## 3. Methods

All analysis is performed in `notebook.ipynb` using Python (pandas, numpy, matplotlib, seaborn):

1. **Data acquisition** — `ak.stock_zh_a_hist()` pulls monthly adjusted prices for all three tickers
2. **Cleaning** — missing value check, date parsing, index alignment
3. **Normalisation** — rebased to 100 at January 2020 for comparable trend visualisation
4. **Return calculation** — monthly simple returns via `pct_change()`
5. **Risk metrics** — annualised volatility = monthly std × √12
6. **Correlation analysis** — pairwise Pearson correlation heatmap
7. **Summary table** — cumulative return, annualised return, annualised volatility, return/risk ratio

---

## 4. Key Findings

- **Moutai led with +61.8% cumulative return** and the *lowest* volatility (28.3%), confirming a superior risk-adjusted profile driven by dominant brand positioning
- **Wuliangye returned +18.0%** with higher volatility (35.5%) — weaker return/risk trade-off than Moutai despite being in the same premium tier
- **Yanghe declined -9.1%** over five years with the highest volatility (35.9%), reflecting structural competitive pressure in the mid-to-high-end segment
- **All three peaked around early 2021** then entered a multi-year correction, consistent with macro headwinds and sector-wide risk-off sentiment
- **High pairwise return correlation (>0.90)** confirms sector-level drivers dominate; holding multiple baijiu stocks offers limited diversification

---

## 5. How to Run

```bash
# 1. Install dependencies
pip install akshare pandas matplotlib seaborn

# 2. Open and run the notebook
jupyter notebook notebook.ipynb
```

> **Note:** AKShare requires a stable connection to domestic Chinese servers (东方财富). If running outside mainland China, a VPN or proxy pointed to a Chinese exit node may be needed. Alternatively, the notebook can be adapted to load data from the included `data/prices.csv` file.

---

## 6. Repository Structure

```
acc102-data-product/
├── notebook.ipynb          # Main analysis notebook
├── README.md               # This file
├── figures/
│   ├── fig1_normalised_price.png
│   ├── fig2_total_return.png
│   ├── fig3_volatility.png
│   ├── fig4_return_distribution.png
│   └── fig5_correlation.png
└── requirements.txt
```

---

## 7. Limitations & Next Steps

- Only three companies covered; broader sector dynamics not captured
- Monthly frequency smooths intra-month price movements
- No fundamental data (P/E, EPS, dividend yield) included
- AKShare pulls from third-party aggregators; minor discrepancies with official exchange data are possible
- Future improvement: add daily data, include fundamental ratios, and extend to the full CSI Baijiu Index
