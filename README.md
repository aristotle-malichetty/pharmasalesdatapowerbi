# Pharmaceutical Sales Analysis Dashboard

A comprehensive Power BI dashboard analyzing 6 years (2014-2019) of pharmaceutical sales data to explore trends, identify high-performing drug categories, and forecast future demand.

## Project Overview

This report provides detailed insights into pharmaceutical sales data, offering a holistic view across multiple dimensions including time periods, product categories, and sales performance metrics. The dashboard enables data-driven decision making through interactive visualizations and trend analysis.

> **Quick View:** Don't have Power BI? [View the dashboard as PDF](Pharma%20Sales%20for%20Power%20BI%20Project.pdf)

## Data Source

This project uses the [Pharma Sales Data](https://www.kaggle.com/datasets/milanzdravkovic/pharma-sales-data) dataset from Kaggle.

| Attribute | Details |
|-----------|---------|
| **Records** | 600,000 transactional records |
| **Time Period** | 6 years (2014-2019) |
| **Data Points** | Date, time of sale, drug brand name, sold quantity |
| **Source** | Point-of-Sale (POS) system from individual pharmacies |
| **Drugs Tracked** | 57 drugs across 8 ATC categories |
| **Creator** | Milan Zdravković |
| **License** | CC BY-NC 4.0 |

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Excel** | Data cleaning and preprocessing |
| **Power BI** | DAX measures, calculated columns, and interactive visualizations |

## Drug Categories Analyzed

The dashboard tracks 8 pharmaceutical drug categories based on ATC classification:

- **M01AB** - Anti-inflammatory (Acetic acid derivatives)
- **M01AE** - Anti-inflammatory (Propionic acid derivatives)
- **N02BA** - Analgesics (Salicylic acid derivatives)
- **N02BE** - Analgesics (Anilides - e.g., Paracetamol)
- **N05B** - Anxiolytics
- **N05C** - Hypnotics and sedatives
- **R03** - Drugs for obstructive airway diseases
- **R06** - Antihistamines

## Dashboard Pages

| Page | Description |
|------|-------------|
| **Read Me** | Project overview and team information |
| **All Drugs Sold by Year** | Yearly sales comparison across all 8 drug categories with N02BE ratio forecasting |
| **Total All Drugs Sold by Month** | Monthly breakdown with pie chart distribution and Top 5 months analysis |
| **Weekly Sold Quantity** | Time series analysis with trend lines and interactive date slicers |
| **Conclusion** | Key findings, insights, and demand forecasting |

## Key Insights

- **Top Performer**: N02BE (Paracetamol/Anilides) consistently has the highest quantity sold every year
- **Peak Performance**: In 2016, N02BE achieved its highest Daily Quantity Sold Ratio
- **Growth Trend**: Total Weekly Quantity Sold shows a steady increase, peaking on January 1, 2017
- **Seasonal Patterns**: February has the highest monthly sales; June has the lowest
- **Future Forecast**: Analysis indicates N02BE will continue to dominate with high demand

## Dashboard Preview

### Welcome Page
![Welcome Page](screenshots/page_1.png)

### All Drugs Sold by Year
![Yearly Analysis](screenshots/page_2.png)

### Total All Drugs Sold by Month
![Monthly Analysis](screenshots/page_3.png)

### Weekly Sold Quantity
![Weekly Trends](screenshots/page_4.png)

### Conclusion
![Conclusion](screenshots/page_5.png)

## Team

**Group 14:**
- **Ahmet Tahir Koylu** - Data Selection, DAX Measures, Calculated Columns, Yearly Visuals
- **Aristotle Malichetty** - Data Cleaning, Monthly Analysis Visuals, DAX Measures
- **Akhil Setty Balija** - Read Me Page, Weekly Quantity Visuals, Conclusions

## Files

```
├── Pharma Sales for Power BI Project.pbix    # Power BI dashboard file
├── Pharma Sales for Power BI Project.pdf     # PDF export of dashboard
├── screenshots/                               # Dashboard page images
│   ├── page_1.png                            # Welcome page
│   ├── page_2.png                            # Yearly analysis
│   ├── page_3.png                            # Monthly analysis
│   ├── page_4.png                            # Weekly trends
│   └── page_5.png                            # Conclusion
├── LICENSE                                    # MIT License
└── README.md                                  # This file
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
