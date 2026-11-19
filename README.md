# 🌏 AI Arbitrage Hunter: Cross-Exchange Crypto Spread Intelligence

[![n8n](https://img.shields.io/badge/Workflow-n8n-FF6D5A?style=for-the-badge&logo=n8n)](https://n8n.io)
[![OpenAI](https://img.shields.io/badge/Intelligence-GPT--4o-412991?style=for-the-badge&logo=openai)](https://openai.com/)
[![Binance](https://img.shields.io/badge/Exchange-Binance-F3BA2F?style=for-the-badge&logo=binance)](https://binance.com)
[![Upbit](https://img.shields.io/badge/Exchange-Upbit-093687?style=for-the-badge)](https://upbit.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

> **Autonomous cross-exchange crypto arbitrage intelligence engine.**  
> Continuously monitors the Kimchi Premium (Binance vs. Upbit), integrates live USD/KRW forex pricing, models slippage & exchange fees, and dispatches GPT-4o-generated executive opportunity dossiers.

---

## ✨ Highlights

*   **⚡ Dual-Exchange Real-Time Monitoring:** Concurrently streams millisecond-level order book data from **Binance (Global)** and **Upbit (South Korea)**.
*   **💱 Live Forex Valuation Engine:** Ingests institutional **USD/KRW** foreign exchange feeds to ensure exact cross-currency price normalization.
*   **🧠 AI Quant Analyst (GPT-4o):** Moves beyond naive spread calculation. Models maker/taker fees, transfer costs, and capital control frictions to evaluate true net risk-adjusted yield.
*   **📧 Executive Opportunity Briefings:** Delivers clean, formatted HTML decision dossiers directly to your inbox when actionable spread thresholds are breached.

---

## 🏗️ Architecture & Execution Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                 CRON SCHEDULE (e.g. 5-30m)                  │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                 PARALLEL DATA INGESTION                     │
│   • Binance API (BTC/USDT)   • Upbit API (BTC/KRW)          │
│   • Open Exchange Rates / Live USD/KRW Forex                │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                 ETL & SPREAD NORMALIZATION                  │
│       Standardizes exchange schemas into unified JSON       │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                  GPT-4o QUANT REASONING                     │
│   • Gross vs. Net spread deduction                          │
│   • Tiered fee subtraction (Maker 0.1% / Taker 0.05% / Gas) │
│   • Signal Generation: [EXECUTE ARBITRAGE / HOLD / AVOID]   │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│              EXECUTIVE HTML DOSSIER VIA EMAIL               │
└─────────────────────────────────────────────────────────────┘
```

---

## 📊 Quantitative Reasoning Model

Traditional bots simply report: *"Spread is $500."*  
**AI Arbitrage Hunter** evaluates the complete friction vector:
> *"Accounting for Binance 0.10% taker fee, Upbit 0.05% trading fee, cross-chain withdrawal gas, and KRW capital repatriation friction, does the gross spread exceed the minimum hurdle rate?"*

### Sample Agent Output
```
Executive Arbitrage Assessment:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
• Route: Binance (Spot) ➔ Upbit (Spot)
• Gross Spread: +$64.20 per BTC (+0.071%)
• Total Friction (Exchange Fees + Network Gas): ~0.082%
• Net Opportunity: -0.011% (NEGATIVE CARRY)

Recommendation: HOLD. 
Do not deploy capital. Current gross premium fails to clear exchange 
and gas hurdles. Await spread expansion above ≥0.35% before initiating transfer.
```

---

## ⚙️ Setup & Deployment

### 1. Import Workflow
1. Open your n8n workspace.
2. Navigate to **Workflows** → **Import from File**.
3. Select `XCodeWraith_Crypto_Arbitrage.json`.

### 2. Configure Credentials
*   **OpenAI API:** Attach your API key (`gpt-4o` enabled).
*   **Gmail / SMTP:** Authenticate your email credentials to receive automated opportunity reports.

### 3. Customize Trigger Intervals
*   Adjust the **Schedule Trigger** node from 30 minutes to 5 minutes for rapid alpha discovery.
*   Specify your target email recipient in the `Send a Message` node.

---

## 👨‍💻 Author

**xCodeWraith**  
GitHub: [@xCodeWraith](https://github.com/xCodeWraith)  
X (Twitter): [@DEV](https://x.com/xCodeWraith)

---

## ⚠️ Disclaimer

*This software is intended strictly for research and educational purposes. Cross-border arbitrage involves substantial execution risks, slippage, withdrawal delays, and jurisdiction-specific regulatory capital constraints (such as the South Korean Foreign Exchange Transactions Act). The author assumes no liability for capital losses incurred.*
