# 📐 Core Logic

### 1. 🧑‍💼 Investor Customization
- Inputs: Investment Horizon (`Short / Mid / Long`) + Risk Profile (`Low / Moderate / High`)
- Determines tolerance and sector bias.

### 2. 📉 Macroeconomic Phase
- Options: `Recession`, `Recovery`, `Expansion`

### 3. 🏢 Sector Mapping
| Macro Stage | Selected Sectors |
|-------------|------------------|
| Expansion | Financials, IT, Consumer Goods |
| Recession | Pharma, FMCG, Utilities |
| Recovery | Industrials, Auto, Infra |

### 4. 🏦 Stock Pooling
- Pulls Indian stock symbols from selected sectors (e.g., `INFY.NS`, `HDFCBANK.NS`)

### 5. 📊 Real-Time Data via `yfinance`
- ROE (proxy for ROIC)
- Free Cash Flow
- Market Cap

### 6. ✅ Screening Conditions
- ROIC > CoE → Value creation
- FCF Yield > 3% → Strong cash generation
