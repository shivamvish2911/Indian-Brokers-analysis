# 📊 Indian Stock Brokers Financial & Market Analytics Dashboard (2021–2026)

[![Live Dashboard](https://img.shields.io/badge/Live%20Dashboard-Open%20in%20Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://app.powerbi.com/view?r=eyJrIjoiN2Y0Mjc5ZGQtNWU4YS00NzFlLThmM2MtNjgxZTM0ODE2MDk4IiwidCI6ImY3NjU2YThkLTIyNGEtNGIxNi04MzRiLWZiZjhjNWM1MjUyYSJ9)
[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop%20%26%20Service-064E3B?style=for-the-badge&logo=powerbi&logoColor=white)](https://app.powerbi.com/)
[![DAX & SVG](https://img.shields.io/badge/DAX-Custom%20SVG%20Visuals-10B981?style=for-the-badge)](https://github.com/shivamvish2911/Indian-Brokers-analysis/tree/main/Dax)
[![Dataset](https://img.shields.io/badge/Dataset-2021--2026%20%7C%2020%20Brokers-0284C7?style=for-the-badge)](https://github.com/shivamvish2911/Indian-Brokers-analysis/tree/main/Data)

> **An end-to-end Business Intelligence & Financial Analytics solution built in Microsoft Power BI to evaluate market share dynamics, active client growth, profitability, MTF lending books, and unit economics across 20 leading Indian stockbrokers from 2021 to 2026.**

🔗 **[Explore Live Interactive Dashboard](https://app.powerbi.com/view?r=eyJrIjoiN2Y0Mjc5ZGQtNWU4YS00NzFlLThmM2MtNjgxZTM0ODE2MDk4IiwidCI6ImY3NjU2YThkLTIyNGEtNGIxNi04MzRiLWZiZjhjNWM1MjUyYSJ9)**

---

## 📌 Table of Contents
1. [Project Overview & Objective](#-project-overview--objective)
2. [Key Business & Financial Insights (FY26)](#-key-business--financial-insights-fy26)
3. [Dashboard Architecture](#-dashboard-architecture)
4. [Data Model & ETL Pipeline](#-data-model--etl-pipeline)
5. [Custom DAX & Inline SVG Engineering](#-custom-dax--inline-svg-engineering)
6. [Exact Repository Structure](#-exact-repository-structure)


---

## 🎯 Project Overview & Objective

Between **2021 and 2026**, India's retail broking industry underwent a major structural shift driven by mobile-first discount platforms, zero-brokerage onboarding, Margin Trading Facility (MTF) expansion, and F&O regulatory updates.

This project unifies 6 years of exchange active-client data, audited financials, tariff structures, and broker metadata into an executive, multi-page Power BI report to answer one core question: **How does user scale compare against unit economics (ARPU & PAT margins) across India's top stockbrokers?**

---

## 💡 Key Business & Financial Insights (FY26)

- **The Top-3 Market Share Shuffle:** **Groww** leads India's retail broking industry with **~1.38 Cr active clients (~29.5% market share)**, while **Angel One** (**~70.0L active clients, ~14.9% share**) edged past **Zerodha** (**~67.7L active clients, ~14.5% share**) in active NSE client base.
- **Scale vs. Monetization (ARPU):** High client volume does not automatically translate into higher revenue per user. Among the top-3 discount brokers, **Zerodha** leads in **ARPU (~₹12,547)** and **PAT Margin (~50.4%)**, compared to **Angel One (~₹7,340 ARPU)** and **Groww (~₹3,354 ARPU)**—highlighting the impact of active F&O trader density and MTF book monetization.
- **The MTF Lending Boom:** Margin Trading Facility (MTF) books have emerged as a major profit engine across both discount and bank-backed brokers, with top players scaling between **₹4,300 Cr and ₹12,800 Cr** by FY26.
- **Bank-Based & Full-Service Resilience:** Traditional bank-based and full-service brokers (**ICICI Direct, Kotak Securities, HDFC Securities, Motilal Oswal**) maintain substantially higher ARPUs (**₹24,000–₹1,03,000+**) driven by MTF interest, advisory, and full-service wealth products.

---

## 🖥️ Dashboard Architecture

### 1. Intro Screen (`INTRO`)
- Custom **2D animated introduction video** (`indian-brokers-analysis-20s-1080p-24fps.webm`) with smooth entry navigation into the analytical report pages.

### 2. Page 1 — Single-Broker Deep-Dive (`Brokers Deep-Dive`)
- **Dynamic Broker Profile Header:** Updates automatically on broker selection with legal entity name, headquarters, founding year, NSE/BSE membership status, and app rating.
- **Custom DAX SVG Pricing & KPI Cards:** Dedicated SVG visual cards showcasing **Account Opening Fee, Equity Delivery Brokerage, DP Charges, Intraday/F&O Fees, and Annual AMC**.
- **6-Year Performance Trends (`FY21–FY26`):** Tracks Active Clients, Net Profit / PAT (with conditional red bar/marker highlighting for negative values), Market Share YoY %, and MTF Book expansion.

### 3. Page 2 — Executive Market Overview (`OVERVIEW`)
- **Dynamic Slicers:** Filter across **Years (`2021`–`2026`)** and **Broker Categories (`Discount`, `Bank-Based`, `Full-Service`)**.
- **Branded Broker Directory & Leaderboard:** Displays Base64-rendered broker logos, operating revenue progress bars, and conditional YoY growth badges (`▲` / `▼`).
- **Macro KPIs & Market Concentration:** Tracks total active clients, MTF book totals, Active-to-Demat conversion ratios, headquarters concentration, and market share rankings.

---

## ⚙️ Data Model & ETL Pipeline

The report is built on a clean **Star Schema** linking two structured Excel workbooks located in the `Data/` directory:

1. **`Data/Brokers Details.xlsx` (`Dim_Broker`):** Master broker dimension table containing `Broker_ID`, `Brand_Name`, `Legal_Entity_Name`, `Category`, `Headquarters`, founding details, app ratings, and Base64-encoded logos sourced from `Assets/Brokers logo/`.
2. **`Data/Brokers Data 2021-2026.xlsx` (`Fact_Brokers_Financials`):** Multi-year fact table (`2021–2026`, 120 records across 20 brokers) covering `Active_Clients`, `Total_Demat_Accounts`, `Operating_Revenue_Cr`, `Net_Profit_PAT_Cr`, `MTF_Book_Cr`, `Complaints_Per_10k`, and fee schedules.

---

## 🧩 Custom DAX & Inline SVG Engineering

All custom DAX formulas and inline SVG visual measures (`Data Category: Image URL`) are documented modularly inside the `Dax/` folder:

- **KPI & Pricing SVG Visuals:** `svg kpi codes.txt`, `SVG Oerview.txt`, `svg badges.txt`
- **Animated & Leaderboard Visuals:** `Active Demat Gauge.txt`, `client growth animated Svg code.txt`, `leader board deatils Svg code.txt`, `Broker details table view.txt`
- **Financial & Growth Measures:** `ARPU of Broker.txt`, `Active demat in %.txt`, `Client Growth YOY.txt`, `Revenue and grwoth .txt`, `YOY bar color .txt`, `key titels measures.txt`, `intro video mesure.txt`

---

## 📂 Exact Repository Structure

```text
Indian-Brokers-analysis/
├── Assets/
│   ├── Brokers logo/                             # Brand logos for all 20 Indian stockbrokers
│   └── Dashboard View/                           # High-res dashboard UI previews & navigation buttons
├── Data/
│   ├── Brokers Data 2021-2026.xlsx               # Multi-year financial & client dataset (FY21–FY26)
│   └── Brokers Details.xlsx                      # Master broker profile & metadata table
├── Dax/
│   ├── ARPU of Broker.txt                        # ARPU calculation measure
│   ├── Active Demat Gauge.txt                    # Custom SVG Active-to-Demat gauge visual
│   ├── Active demat in %.txt                     # Active-to-Demat conversion ratio measure
│   ├── Broker details table view.txt             # Branded table row SVG measure
│   ├── Client Growth YOY.txt                 # Year-over-Year client growth measure
│   ├── Revenue and grwoth .txt                   # Revenue bar & growth badge SVG measure
│   ├── SVG Oerview.txt                           # Overview page custom SVG KPI cards
│   ├── YOY bar color .txt                        # Conditional formatting for positive/negative bars
│   ├── client growth animated Svg code.txt       # Animated SVG growth indicator
│   ├── intro video mesure.txt                    # Intro video HTML/SVG embed measure
│   ├── key titels measures.txt                   # Dynamic page & card title measures
│   ├── leader board deatils Svg code.txt         # Broker leaderboard SVG visual
│   ├── svg badges.txt                            # Segment & rating pill badge SVGs
│   └── svg kpi codes.txt                         # Deep-dive fee & pricing SVG KPI cards
├── Indian_Stock_Brokers_Dashboard.pbix           # Main Power BI Desktop report file
├── indian-brokers-analysis-20s-1080p-24fps.webm  # 2D animated dashboard intro video
└── README.md                                     # Project documentation
