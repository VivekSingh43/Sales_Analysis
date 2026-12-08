# Sales Analysis: Shopping Trends & Customer Insights

## Project Overview
This project explores shopping and sales patterns in a retail dataset using Python. The analysis focuses on customer demographics, order activity across states, spending by gender and age group, marital status, occupation, and product category.

The goal is to turn transaction-level records into understandable customer and sales patterns that can help inform retail marketing, merchandising, and regional planning.

## Business Questions
- Which gender group contributes more to recorded sales amount?
- Which age groups contribute the most sales?
- Which states have the highest recorded order counts?
- How do customer demographics, marital status, and occupation relate to shopping activity?
- Which product categories contribute most to recorded sales?

## Dataset & Scope
- **Rows initially loaded:** 11,251
- **Columns initially loaded:** 15
- **Source file expected by notebook:** `Sale_analysis_project_DATASET.csv`
- **Analysis fields include:** Gender, Age Group, Age, Marital_Status, State, Zone, Occupation, Product_Category, Orders, and Amount.
- `Status` and `unnamed1` are removed because they contain no populated values in the notebook output.
- 12 records have missing `Amount` values and are dropped.
- **Rows remaining after cleaning:** 11,239

> The CSV is not included with this README. Add the dataset to the repository only if you have permission to redistribute it; otherwise document where it can be obtained.

## Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Workflow
1. Import Python data analysis and visualization libraries.
2. Load the CSV into a Pandas DataFrame.
3. Inspect dataset shape, schema, data types, and missing values.
4. Remove fully empty columns (`Status`, `unnamed1`).
5. Drop rows with missing values.
6. Aggregate and visualize shopping patterns by gender, age group, state, marital status, occupation, and product category.

## Key Findings from the Notebook
### Gender
- Female customer records contribute **74,335,856.43** in recorded `Amount`.
- Male customer records contribute **31,913,276.00**.
- Female records account for approximately **70.0%** of the combined recorded amount, while male records account for approximately **30.0%**.

### Age Group
- The **26–35** age group has the highest recorded sales amount: **42,613,443.94** (approximately **40.1%** of the total).
- The **36–45** group is second: **22,144,995.49** (approximately **20.8%**).
- The **18–25** group contributes **17,240,732.00** (approximately **16.2%**).
- The **0–17** group has the lowest recorded amount among the listed groups: **2,699,653.00**.

### State Order Activity
The notebook’s state-level order aggregation ranks:
1. Uttar Pradesh — **4,807**
2. Maharashtra — **3,810**
3. Karnataka — **3,240**
4. Delhi — **2,740**
5. Madhya Pradesh — **2,252**

These figures are sums of the dataset's `Orders` field grouped by state, not necessarily unique order IDs.

## Business Interpretation
- The female segment contributes the largest share of recorded sales value in this dataset. It may be a strong audience for targeted campaigns, but the analysis does not establish why this difference exists.
- Customers aged 26–35 form the largest sales-value segment, followed by customers aged 36–45. These groups could be prioritized for relevant promotions and product discovery.
- Uttar Pradesh, Maharashtra, Karnataka, and Delhi lead the state-level `Orders` aggregation. Regional campaign and inventory planning could use these locations as initial focus areas.
- The notebook explores marital status, occupation, and product category, but the saved outputs do not provide exact group totals for those charts. Avoid quoting precise rankings or amounts for these dimensions without rerunning the relevant cells against the source CSV.

## Recommendations
1. **Segment marketing:** Test campaigns aimed at female customers and the 26–45 age range, while comparing conversion and incremental revenue against a control group.
2. **Regional focus:** Review demand and fulfillment performance in Uttar Pradesh, Maharashtra, Karnataka, and Delhi before increasing regional promotional spend.
3. **Category strategy:** Re-run category-level aggregations and identify the leading categories, then evaluate availability, margin, and repeat purchase behavior before changing assortment.
4. **Measure outcomes:** Track campaign conversion, average order value, revenue per customer, repeat purchase rate, and return/cancellation rates.
5. **Improve analytical depth:** Add monthly/seasonal trends, customer-level frequency, average spend per order, and state/category cross-tabs if the necessary fields are available.

## Limitations
- The dataset’s time period and currency are not specified in the notebook; amounts are reported in the dataset’s native units.
- The notebook uses demographic group totals, which can be affected by differences in customer counts. Per-customer and per-order metrics would help compare groups fairly.
- The `Orders` field is summed by state; this should not be described as a count of unique orders unless the data definition confirms it.
- The notebook drops 12 rows with missing `Amount` rather than imputing or investigating them.
- The notebook does not establish causality. Recommendations are hypotheses to test, not proven outcomes.
- Exact outputs for occupation, marital status, and product category should be recomputed from the original CSV before publishing numerical claims.

## How to Run
1. Place `Sale_analysis_project_DATASET.csv` in the same folder as the notebook, or update the notebook's file path.
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Open `Sales_Analysis.ipynb` in Jupyter or upload it to Google Colab.
4. Run the notebook cells from top to bottom.

## Repository Structure
```text
sales-analysis/
├── Sales_Analysis.ipynb
├── Sale_analysis_project_DATASET.csv   # include only if redistribution is permitted
├── README.md
├── Sales_Analysis_Presentation.pptx
└── requirements.txt
```

## Conclusion
The notebook identifies clear sales-value differences by gender and age group, along with state-level variation in the `Orders` aggregation. The strongest documented segments are female customers and customers aged 26–35, while Uttar Pradesh leads the state order aggregation. These patterns can guide further targeted analysis and controlled business experiments, but should be validated with customer counts, per-customer metrics, profitability, and time-based trends before major decisions.

---
*This README is based on the analysis and saved outputs in the uploaded notebook. Where the notebook output did not expose exact numerical results, no figures have been invented.*
