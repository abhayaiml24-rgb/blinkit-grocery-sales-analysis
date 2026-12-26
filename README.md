# 🛒 BlinkIT Grocery Sales Analysis

A Python data-analytics project that turns BlinkIT grocery sales data into clear business insights about **products, outlets and locations**, and ends with practical recommendations for management.

**Domain:** Retail & Grocery Sales Analytics · **Company:** Sapphire IQ
**Tools:** Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy · Jupyter Notebook

![Sales by outlet](figures/08_sales_by_outlet.png)

## Project structure
```
blinkit-grocery-sales-analysis/
├── BlinkIT_Grocery_Sales_Analysis.ipynb   # full analysis (outputs included)
├── data/
│   ├── raw/BlinkIT_Grocery_Data.xlsx
│   └── processed/blinkit_clean.csv
├── figures/                                # charts saved from the notebook
├── requirements.txt
└── README.md
```

## What the notebook covers
It follows the four objectives of the project brief, one section per task (1.1 to 4.4):

| Objective | What was done |
|---|---|
| **1. Understand the business** | Product types, outlet types and locations, overall sales and customer ratings |
| **2. Check data reliability** | Missing values, duplicates, outliers and inconsistent labels, followed by documented cleaning |
| **3. Find sales drivers** | Item type, outlet type, location tier, size, visibility, weight and rating compared with sales, using correlations and ANOVA tests |
| **4. Support decisions** | Pareto analysis, top vs bottom comparison, improvement areas, 7 recommendations |

## Dataset
8,523 sales records · 1,559 unique items · 16 item types · 10 outlets.
Columns: `Item Fat Content, Item Identifier, Item Type, Outlet Establishment Year, Outlet Identifier, Outlet Location Type, Outlet Size, Outlet Type, Item Visibility, Item Weight, Sales, Rating`.

### Data issues found and fixed
- `Item Fat Content` spelled five ways (`LF`, `low fat`, `reg`, ...), and non-consumable items labelled "Low Fat". Standardised, and non-consumables set to **Non-Edible**.
- 1,463 missing `Item Weight` values (all from outlets OUT027 and OUT019). 1,459 filled from the same item in other outlets, 4 from the item-type median.
- 526 rows with `Item Visibility = 0`, which is impossible. Replaced with the item's average visibility.
- `Outlet Size` is inconsistent for OUT010, OUT017 and OUT045. These are flagged, and size findings use only the other 7 outlets.

## Key findings
- **Total sales are 1,201,681** across 8,523 records, with an average rating of **3.97 / 5**.
- **Top 5 item types bring in 59% of sales**: Fruits & Vegetables, Snack Foods, Household, Frozen Foods and Dairy.
- **The 8 supermarkets perform almost identically** (total sales within about 3% of each other). The **2 Grocery Stores sell only about 58% as much**, because they stock about 530–555 items against about 930.
- **Outlet type, location tier, visibility, weight and rating show no link with sales per record.** An item's Sales value is almost the same in every outlet: the item itself explains 99.97% of the variation.
- Biggest opportunity: expanding the Grocery Stores' range could be worth up to roughly **9% of total sales** (an upper-bound illustration).

## Run locally
```bash
git clone https://github.com/abhayaiml24-rgb/blinkit-grocery-sales-analysis.git
cd blinkit-grocery-sales-analysis
python -m pip install -r requirements.txt
python -m jupyter notebook BlinkIT_Grocery_Sales_Analysis.ipynb
```
Open the notebook from the project root folder so the relative data path works, then choose **Run All**.

## Limitations
The data has no date, quantity or customer column, so time trends are not possible and it is unclear whether `Sales` is revenue or an item price level. Findings are associations, not proof of cause.

## Author
Abhay Sharma · BE AI & ML, CMR Institute of Technology, Bengaluru
