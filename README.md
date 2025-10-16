# 🚴 Tomen Bike Share: Revenue Optimization Analysis

## 🎯 Project Goal & Key Performance Indicator (KPI)

This project analyzes Tomen Bike Share's usage data to identify untapped revenue opportunities, focusing on shifting strategy from the mature commuter market to the high-growth leisure segment.

| KPI Component | Details |
| :--- | :--- |
| **KPI Focus** | **Weekend Leisure Revenue Growth Rate** |
| **Insight** | Peak profits occur during commuter rush hours (7-8 AM, 5-6 PM). The **9:00 AM – 6:00 PM window on Thursday, Friday, and Saturday** shows moderate profit and is the primary growth opportunity (casual/leisure riders). |
| **Goal** | Achieve a **15% increase** in total profit generated during this specific non-commuter window over the next quarter. |
| **Strategy** | Implement **dynamic pricing** for long-duration rentals and targeted promotional passes to maximize profit from leisure customers. |

-----

## 🛠️ Tools and Technologies

| Category | Tool | Purpose in Project |
| :--- | :--- | :--- |
| **Data Analysis** | Python (Pandas, NumPy) | Data cleaning, transformation, and statistical analysis (KPI calculation). |
| **Data Storage/Processing** | SQL (or PostgreSQL/MySQL) | Data manipulation and aggregation to prepare source data. |
| **Visualization** | Power BI | Interactive dashboard creation for visual monitoring of hourly/daily KPIs. |
| **Version Control**| Git & GitHub | Project management and collaboration. |

-----

## 📂 Project Structure

This repository is organized to follow a standard data analysis workflow:

```
Tomen-Bike-Data-main/
├── data/
│   └── data.csv          # Raw data file used for analysis.
├── sql/
│   └── create_tables.sql # SQL script for database schema and data loading.
├── reports/
│   └── TomenBikeShare_Report.pbix  # The Power BI report file.
└── README.md             # This document.
```

-----

By focusing operational resources and marketing efforts on the newly defined KPI window (Thu-Sat, 9 AM - 6 PM), Tomen Bike Share can effectively capture the higher-value leisure market and achieve sustainable revenue diversification.
