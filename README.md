# BlinkIT Grocery Sales Analysis

An exploratory data analysis (EDA) project on BlinkIT grocery sales data. The goal is to understand what drives sales performance and to give management data-backed recommendations for improving revenue.

---

## Table of Contents

- [Project Objective](#project-objective)
- [Business Questions](#business-questions)
- [Dataset](#dataset)
- [Tools and Technologies](#tools-and-technologies)
- [Project Structure](#project-structure)
- [Analysis Workflow](#analysis-workflow)
- [Key Insights](#key-insights)
- [Recommendations](#recommendations)
- [How to Run](#how-to-run)
- [Author](#author)

---

## Project Objective

To analyze BlinkIT grocery sales data and identify:

- Which products and outlets contribute most to sales
- Which factors (visibility, weight, ratings, outlet characteristics) influence sales
- Where performance can be improved, and how

---

## Business Questions

### Find Out What Is Driving Better Sales Performance

| Task | Description |
|---|---|
| 3.1 | Find out which types of products are selling more |
| 3.2 | Find out which types of outlets are performing better |
| 3.3 | Understand whether product visibility, weight, ratings, and outlet characteristics are connected with sales |
| 3.4 | Compare better-performing and lower-performing products and outlets to understand the difference |

### Help Management Make Better Business Decisions

| Task | Description |
|---|---|
| 4.1 | Identify the products that are contributing more to sales |
| 4.2 | Identify the outlets and locations that are performing better |
| 4.3 | Identify products, outlets, and areas where performance can be improved |
| 4.4 | Provide practical suggestions to improve sales and overall business performance |

---

## Dataset

The dataset contains item-level and outlet-level sales records.

| Column | Description |
|---|---|
| Item Identifier | Unique product ID |
| Item Type | Product category (e.g., Snack Foods, Dairy) |
| Item Fat Content | Fat content category of the product |
| Item Weight | Weight of the product |
| Item Visibility | Share of display area allocated to the product |
| Outlet Identifier | Unique outlet ID |
| Outlet Establishment Year | Year the outlet was established |
| Outlet Size | Size of the outlet (Small / Medium / High) |
| Outlet Location Type | Location tier (Tier 1 / 2 / 3) |
| Outlet Type | Type of outlet (Grocery Store / Supermarket Type) |
| Rating | Customer rating of the product |
| Sales | Sales amount |

---

## Tools and Technologies

- **Python 3**
- **Pandas** – data cleaning and aggregation
- **NumPy** – numerical operations
- **Matplotlib** and **Seaborn** – data visualization
- **Jupyter Notebook** – analysis environment

---

## Project Structure

```
Blinkit_Grocery_Analysis/
│
├── data/
│   └── blinkit_data.csv          # Dataset
├── notebook/
│   └── blinkit_analysis.ipynb    # Main analysis notebook
├── README.md
└── requirements.txt
```

> Update the file and folder names above to match your repository.

---

## Analysis Workflow

1. **Data Loading and Cleaning**
   Standardize categories (e.g., Fat Content labels), handle missing values, and check for duplicates.

2. **Product Analysis**
   Total, average, and count of sales by Item Type; contribution percentage and Pareto (cumulative) analysis.

3. **Outlet Analysis**
   Sales by Outlet Type, Outlet Size, Location Type, and individual Outlet Identifier.

4. **Relationship Analysis**
   Correlation between Item Visibility, Item Weight, Rating, and Sales.

5. **Top vs. Low Performer Comparison**
   Compare the top 25% and bottom 25% of sales records across product and outlet characteristics.

6. **Improvement Areas and Recommendations**
   Identify weak products, outlets, and locations, then propose practical actions.

---

## Key Insights

> Replace the placeholders below with your actual results.

- **Top products:** [Item A], [Item B], and [Item C] together contribute about [X]% of total sales.
- **Best outlets:** [Outlet Type] outlets in [Tier] locations deliver the highest sales.
- **Visibility and sales:** The correlation between item visibility and sales is [value], indicating [weak / moderate / strong] connection.
- **Ratings and sales:** Ratings show [value] correlation with sales.
- **Weak areas:** [Item Types] and [Outlet IDs] show the lowest performance.

---

## Recommendations

| Finding | Recommendation |
|---|---|
| A few item types drive most of the sales | Prioritize inventory availability and promotion for these products |
| Bottom item types underperform | Introduce bundle offers or discounts; reallocate shelf space to high performers |
| Specific outlets or locations lag behind | Increase stock of top-selling products and run targeted local marketing |
| High visibility but low sales | Review pricing, quality, and ratings before changing placement |
| Low-rated products | Improve quality or review supplier performance |
| A particular outlet type performs strongly | Replicate this format in new or underperforming locations |

---

## How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/aazibqureshi/Blinkit_Grocery_Analysis.git
   cd Blinkit_Grocery_Analysis
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. **Launch the notebook**
   ```bash
   jupyter notebook
   ```

4. Open the analysis notebook and run all cells.

---

## Author

**Mohammed Aasim Qureshi**
GitHub: [aazibqureshi](https://github.com/aazibqureshi)
