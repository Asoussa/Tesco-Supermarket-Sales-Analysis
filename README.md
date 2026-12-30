# Supermarket Sales Analysis

I cleaned four years of supermarket order lines, looked at what sells and when, then fitted a regression to predict order value and clustered customers by how they buy.

> **Screenshot placeholder:** drop your Power BI dashboard image here, for example `![Sales dashboard](images/dashboard.png)`.

## Data

`uncleaned_Store_Data.csv`: 10,780 order lines and 22 columns. Each row is one product on one order, with order and ship dates, ship mode, customer, segment, country, city, state, region, product name, category, sub-category, sales, cost per unit, total cost, tax, freight and quantity. Every row is a United States order, placed between 2015 and 2018.

One thing to know: the repo is named after Tesco, but the data is a US retail order export, not Tesco's. The analysis is the same either way.

## Stack

Python with pandas and numpy for cleaning, plotly, matplotlib and seaborn for charts, scikit-learn for the regression and the clustering, Power BI for the dashboard (`final_project[1].pbix`).

## How it works

1. **Cleaning.** Parsed the two date columns as real dates, turned postal code into a number, and dropped the 1,078 rows (10%) that had no customer name, ship date, region, city or sub-category. Dropped 37 duplicate rows. 9,665 rows were left.
2. **Outliers.** Capped every numeric column at 1.5 times the interquartile range instead of deleting rows, so the long tail of large orders stops stretching the charts.
3. **Features.** Added shipping duration in days from ship date minus order date, and set the few negative durations to 0.
4. **Exploration.** Monthly sales trend, total sales by category, quantity by ship mode, and box plots per numeric column.
5. **Regression.** Encoded the text columns with `LabelEncoder`, then trained a `LinearRegression` on 15 features to predict `Sales`, with a 70/30 split (6,765 rows to train, 2,900 to test).
6. **Clustering.** Aggregated to one row per customer (total sales, quantity, tax, freight), scaled those four columns with `StandardScaler`, then ran `KMeans` with 3 clusters.
7. **Dashboard.** The cleaned table went into Power BI for the interactive version.

## Results

- Linear regression on order value: **R² 0.9998, RMSE 3.06** on the 2,900 test rows.
- KMeans with 3 clusters: **silhouette 0.5172**, inertia 988.41.

Read the R² with care. Tax in this dataset is a flat 10.05% of Sales, and freight and total cost are also derived from the order value, so the model is partly reading the answer off one of its own inputs. The near perfect fit is leakage, not a real forecasting result. To make this a genuine prediction I would drop `Tax`, `Freight` and `Total Cost` from the features and try to predict from customer, product and timing information only.

The silhouette score of 0.52 says the three customer groups are real but not sharply separated, which is normal for spend data with a long tail.

## How to run

```bash
pip install pandas numpy scikit-learn plotly matplotlib seaborn
```

1. Open `Final_project (2).ipynb` and change the `read_csv` path at the top to point at `uncleaned_Store_Data.csv`.
2. Run all cells. The cleaned table is written out as `final_project.csv`, which is the same file as `final_project (1).csv` in this repo.
3. Open `final_project[1].pbix` in Power BI Desktop for the dashboard.
