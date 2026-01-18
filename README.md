# Matcha & Tea Market Analysis

A data exploration project analyzing matcha market dynamics, the rise of hojicha, and comparative tea export trends from Japan (2020-2025).

## 🔍 Research Questions

1. How has matcha interest evolved over time (2021-2025)?
2. What's the relationship between search interest and actual export data?
3. Is hojicha emerging as a notable alternative to matcha?
4. How do different tea types (matcha, black tea) compare in Japan's export portfolio?
5. What features can we engineer to better understand market dynamics?

## 📊 Datasets

### 1. `google_trends_matcha_data.csv`
Monthly search interest data from Google Trends (February 2021 - January 2026).

| Column Name | Type | Unit | Description |
|------------|------|------|-------------|
| `date` | Date | YYYY-MM-DD | Month of the search data |
| `matcha` | Integer | Index (0-100) | Search interest for "matcha" |
| `hojicha` | Integer | Index (0-100) | Search interest for "hojicha" |
| `matcha shortage` | Integer | Index (0-100) | Search interest for "matcha shortage" |
| `oolong` | Integer | Index (0-100) | Search interest for "oolong" |
| `chai` | Integer | Index (0-100) | Search interest for "chai" |
| `isPartial` | Boolean | True/False | Whether the data for that month is partial |

### 2. `japan_tea_exports_merged.csv`
Japan's tea export data from UN Comtrade (2020-2024), with derived metrics.

| Column Name | Type | Unit | Description |
|------------|------|------|-------------|
| `year` | Integer | Year | Export year (2020-2024) |
| `total_tea_value_usd` | Float | USD | Total value of all tea exports (HS 0902) |
| `total_tea_qty_kg` | Float | Kilograms | Total quantity of all tea exports in kg |
| `matcha_value_usd` | Float | USD | Value of matcha/green tea exports (HS 090210) |
| `matcha_qty_kg` | Float | Kilograms | Quantity of matcha/green tea exports in kg |
| `black_tea_value_usd` | Float | USD | Value of black tea exports (HS 090230) |
| `black_tea_qty_kg` | Float | Kilograms | Quantity of black tea exports in kg |
| `matcha_share_pct` | Float | Percent | Matcha's share of total tea export value (%) |
| `black_tea_share_pct` | Float | Percent | Black tea's share of total tea export value (%) |
| `matcha_yoy_growth_pct` | Float | Percent | Year-over-year growth rate for matcha exports (%) |
| `black_tea_yoy_growth_pct` | Float | Percent | Year-over-year growth rate for black tea exports (%) |
| `total_tea_yoy_growth_pct` | Float | Percent | Year-over-year growth rate for total tea exports (%) |

### 3. Raw Trade Data (`trade dataset/`)
Three CSV files containing raw UN Comtrade export data:
- `TradeData_1_19_2026_0_5_45.csv` - All tea exports (HS 0902)
- `TradeData_1_19_2026_0_6_24.csv` - Matcha/green tea (HS 090210)
- `TradeData_1_19_2026_0_6_41.csv` - Black tea (HS 090230)

## 📁 Project Structure

```
matcha-dataset/
├── google_trends_data.ipynb          # Notebook for collecting Google Trends data
├── google_trends_matcha_data.csv     # Google Trends search interest data
├── merge_comtrade_dataset.ipynb      # Merges raw trade data into single dataset
├── japan_tea_exports_merged.csv      # Cleaned & merged trade export data
├── matcha_popularity_analysis.ipynb  # Main analysis notebook with visualizations
├── trade dataset/                    # Raw UN Comtrade export data
└── README.md                          # This file
```

## 🔬 Analysis Highlights

### Key Findings

**Matcha Market:**
- CAGR of ~5.6% in search interest (2021-2025)
- Strong correlation between search trends and export value
- Demand-supply gap analysis reveals market tension points
- 20+ engineered features for market dynamics

**Trade Patterns:**
- Matcha dominates Japan's tea export value
- Price per kg analysis shows premium positioning
- Export trends align with global demand indicators

### Analytical Methods

- **Time Series Analysis**: 3-month and 6-month moving averages
- **Growth Calculations**: Year-over-year growth rates and CAGR
- **Correlation Analysis**: Pearson correlation between search interest and exports
- **Price Indexing**: Base year 2020 for trend analysis
- **Feature Engineering**: 20+ derived metrics including momentum indicators, volatility measures, dominance scores, and market concentration indices

### Visualizations

The main analysis notebook includes:
- Time series plots of search trends
- Export value and quantity comparisons
- Correlation heatmaps
- Growth rate visualizations
- Demand-supply gap analysis
- Market positioning charts
- Comprehensive dashboard with key metrics

## 🚀 Getting Started

### Requirements

```python
pandas
numpy
matplotlib
seaborn
scipy
```

### Running the Analysis

1. Install dependencies
2. Run `merge_comtrade_dataset.ipynb` to process raw trade data (if needed)
3. Open `matcha_popularity_analysis.ipynb` for the full analysis

## 📝 Data Sources

- **Google Trends**: Monthly search interest data for various tea types
- **UN Comtrade**: Japan tea export statistics (HS codes: 0902, 090210, 090230)

## ⚠️ Limitations

- Search interest is a proxy for demand, not actual consumption
- Export data represents supply from Japan only (major but not sole producer)
- No geographic breakdown of demand/supply
- Analysis limited to 5-year timeframe (2020-2025)

## 📅 Last Updated

January 2026

---

*Data Exploration Project - 2025*

