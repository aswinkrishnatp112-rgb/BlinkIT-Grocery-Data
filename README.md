# BlinkIT-Grocery-Data

An exploratory data analysis (EDA) project in Python examining supermarket sales across **8,523 records** and **12 attributes**—including product categories, fat content, outlet types, shelf visibility, and sales performance.

## Key Findings
- **Total Sales:** `1,201,681.49` (Average sales per item/record: `140.99`)
- **Average Product Visibility:** `6.61%`
- **Category Concentration:** The top 4 product categories generate **50.6%** (`608,093.41`) of total sales, while the remaining 12 categories account for **49.4%** (`593,588.08`).
  - **Top Category:** *Fruits and Vegetables* (`178,124.08`)
  - **Lowest Category:** *Seafood* (`9,077.87`)
- **Outlet Performance:** *Supermarket Type1* leads total sales (`787,549.89`), followed by *Grocery Store* (`151,939.15`), *Supermarket Type2* (`131,477.78`), and *Supermarket Type3* (`130,714.67`).
- **Visibility vs. Sales:** Linear correlation between `Item Visibility` and `Sales` is virtually zero (`-0.0013`), indicating visibility alone does not drive higher sales in this dataset.

## Visualizations
- `images/sales_by_outlet_type.png` — Total sales across outlet types
- `images/sales_by_outlet_fat_content.png` — Low Fat vs. Regular sales breakdown by outlet type
- `images/visibility_vs_sales.png` — Scatter plot and trendline of product visibility against sales

## Tools Used
- Python (`pandas`, `numpy`, `matplotlib`, `seaborn`)
- Jupyter / Google Colab
