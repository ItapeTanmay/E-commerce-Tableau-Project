# E-Commerce Analytics Project

A comprehensive data analytics solution for global e-commerce operations, delivering actionable insights on sales performance, profitability, and customer segmentation across multiple regions and product categories.

## 📌 Project Overview

This project analyzes e-commerce transaction data across 5 major global regions, identifying profit optimization opportunities, discount strategy impacts, and customer value drivers. The analysis covers 484K+ in total sales with detailed profitability metrics across product categories, customer segments, and geographic regions.

**Project Type:** Data Analytics | Business Intelligence  
**Status:** ✅ Complete  
**Last Updated:** 2024

---

## 🎯 Key Insights

### Sales & Profitability Analysis
- **Total Sales:** $484,559.34
- **Total Profit:** $158,872.32
- **Overall Profit Margin:** 20.02%

### Regional Performance
| Region | Sales | Profit | Profit Margin |
|--------|-------|--------|---------------|
| Europe | $137,006.20 | $45,672.16 | 22.99% |
| North America | $133,876.38 | $45,250.09 | 24.46% |
| Asia Pacific | $121,707.51 | $39,116.61 | 16.71% |
| South America | $46,051.13 | $14,680.98 | 12.11% |
| Middle East & Africa | $45,918.12 | $14,152.48 | 15.99% |

### Product Category Performance
| Category | Sales | Profit | Profit Margin |
|----------|-------|--------|---------------|
| Furniture | $256,274.68 | $81,171.57 | 27.13% |
| Technology | $139,518.22 | $48,268.65 | 28.68% |
| Clothing & Accessories | $69,375.63 | $26,112.94 | 29.23% |
| Office Supplies | $19,390.81 | $3,319.16 | -4.01% ⚠️ |

### Impact of Discount Strategy
| Discount Level | Sales | Profit | Profit Margin |
|----------------|-------|--------|---------------|
| Low | $261,418.45 | $96,834.43 | 25.42% |
| Medium | $164,210.55 | $49,435.61 | 16.76% |
| High | $53,502.03 | $11,873.96 | 8.67% |
| Very High | $5,428.31 | $728.32 | 8.17% |

**Key Finding:** Lower discounts correlate with 3x higher profit margins. Aggressive discounting erodes profitability significantly.

### Customer Segment Analysis
| Segment | Sales | Profit | % of Total Profit |
|---------|-------|--------|-------------------|
| Consumer | $256,287.74 | $87,300.36 | 54.88% |
| Corporate | $146,050.39 | $44,463.44 | 27.97% |
| Home Office | $82,221.21 | $27,108.52 | 17.05% |

---

## 🔍 Critical Findings

### ⚠️ Problem Areas
1. **Office Supplies Deficit:** Negative profit margin of -4.01% indicates pricing below cost
2. **Discount Erosion:** Aggressive discounting reduces margins from 25.4% to 8.2%
3. **Asia Pacific Underperformance:** Lowest profit margin (16.71%) despite high sales volume

### 💡 Opportunities
1. **Discount Optimization:** Implementing strict discount caps could increase margins by 15-20%
2. **Geographic Expansion:** South America & MENA regions have growth potential with existing infrastructure
3. **Category Strategy:** 
   - Scale Furniture & Technology (highest margins)
   - Restructure Office Supplies pricing or discontinue unprofitable SKUs
4. **Customer Focus:** Increase consumer segment targeting (highest profit contributor)

---

## 📊 Project Deliverables

### 1. **Data Files**
- `global_ecommerce_sales.csv` - Aggregated summary analysis with regional and category breakdowns
- `ecommerce_sales.xlsx` - Complete transaction dataset with working sheets and pivot tables
  - Sheet 1: Raw sales data (15 columns, 500+ transactions)
  - Sheet 2: Enhanced data with calculated metrics
  - Sheet 3: Pre-built pivot tables for quick analysis

### 2. **Visualizations**
- `E-commerce_Project.twb` - Tableau workbook with interactive dashboards
  - Regional sales and profitability maps
  - Category performance comparison charts
  - Discount impact visualization
  - Customer segment analysis dashboards
  - Time-series trend analysis

### 3. **Documentation**
- Comprehensive analysis report with actionable recommendations
- Data dictionary and metric definitions
- Executive summary for stakeholder presentation

---

## 🛠️ Technology Stack

| Component | Technology |
|-----------|-----------|
| **Data Processing** | Python 3, Pandas, NumPy |
| **Spreadsheet Analysis** | Microsoft Excel, Pivot Tables |
| **Visualization** | Tableau Public/Desktop |
| **Data Format** | CSV, XLSX, structured datasets |

---

## 📈 Metrics & KPIs Tracked

- **Total Sales & Profit**
- **Profit Margin** (%)
- **Regional Performance** (5 regions)
- **Category Performance** (4 categories)
- **Customer Segments** (3 segments)
- **Discount Impact Analysis** (4 discount levels)
- **Payment Methods Distribution**
- **Order Volume & Trends**

---

## 🚀 How to Use This Project

### For Data Analysis
1. Open `ecommerce_sales.xlsx` in Excel or Python pandas
2. Review the Working_Sheet for complete records with all calculated metrics
3. Use Pivot_Table sheet for quick summaries

### For Visualizations
1. Open `E-commerce_Project.twb` in Tableau
2. Interact with dashboards to filter by region, category, or customer segment
3. Export visualizations for presentations and reports

### For Development/Reproduction
```bash
# If using Python for analysis
pip install pandas openpyxl

# Read the data
import pandas as pd
df = pd.read_excel('ecommerce_sales.xlsx', sheet_name='global_ecommerce_sales')

# Explore the data
df.info()
df.describe()
```

---

## 📋 Data Dictionary

| Column | Description |
|--------|-------------|
| Order_ID | Unique order identifier |
| Order_Date | Date of transaction |
| Total_Sales | Revenue from order |
| Profit | Net profit from order |
| Profit_Margin | Profit as percentage of sales |
| Region | Geographic region (5 options) |
| Product_Category | Product type (4 categories) |
| Customer_Segment | Customer classification |
| Discount_Category | Discount level applied |
| Payment_Method | Payment type used |

---

## 💼 Business Recommendations

### Immediate Actions (0-3 months)
1. **Price Review:** Restructure Office Supplies pricing to achieve 10%+ margin
2. **Discount Policy:** Cap discounts at "Medium" level to preserve margins
3. **Quick Wins:** Promote Furniture and Technology (highest margin items)

### Medium-term (3-6 months)
1. **Regional Strategy:** Develop market entry plan for South America & MENA
2. **Customer Program:** Launch targeted campaigns for Consumer segment
3. **Category Mix:** Optimize product portfolio based on profitability

### Long-term (6-12 months)
1. **Market Expansion:** Scale into high-potential geographic regions
2. **Channel Optimization:** Develop region-specific strategies
3. **Customer Loyalty:** Create programs targeting high-value consumer segment

---

## 📊 Project Statistics

- **Total Transactions Analyzed:** 500+
- **Geographic Regions:** 5
- **Product Categories:** 4
- **Customer Segments:** 3
- **Data Points per Transaction:** 15+
- **Analysis Period:** Full year

---

## 🤝 Contributing

This is a completed analytics project. For improvements or custom analysis:
1. Fork the repository
2. Add custom queries or visualizations
3. Submit pull requests with enhanced insights

---

## 📝 License

This project is shared for educational and business intelligence purposes.

---

## 📧 Contact & Questions

For questions about this analysis or to discuss implementation of recommendations, feel free to reach out.

---

## 🙏 Acknowledgments

- Data source: Global E-Commerce Transaction Database
- Analysis performed using industry-standard tools and methodologies
- Visualizations created with Tableau for interactive exploration

---

**Last Updated:** April 2026  
**Status:** Analysis Complete | Ready for Implementation
