# Customer Shopping Behavior Analysis

An end-to-end retail analytics project exploring 3,900 customer purchase records. The workflow uses Python for data preparation, PostgreSQL for business queries, and Power BI for an interactive customer behavior dashboard.

## Project Goals

This project examines purchasing patterns, customer segments, product preferences, and subscription behavior to support retail decisions. It asks questions such as:

- How does revenue compare across customer genders and age groups?
- Which products have the highest average review ratings or discount rates?
- How do average purchase amounts compare across shipping methods?
- Do subscribers and non-subscribers differ in average spend and revenue?
- How are customers distributed across new, returning, and loyal segments?
- Which products are most frequently purchased within each category?

## Project Files

| File | Purpose |
| --- | --- |
| `customer_shopping_behavior.csv` | Source dataset with 3,900 purchase records and 18 columns |
| `customer_shopping_behavior.ipynb` | Python data inspection, cleaning, feature engineering, and PostgreSQL loading workflow |
| `customer_shopping_behavior.sql` | Ten PostgreSQL business analysis queries |
| `customer_shopping_behavior.pbix` | Power BI dashboard with KPI cards, category and age group views, and slicers |
| `customer_shopping_behavior.pdf` | Project report covering the dataset, preparation steps, and selected query results |

## Dataset

The dataset contains customer and transaction attributes, including:

- **Customer profile:** customer ID, age, gender, location, subscription status
- **Purchase details:** item, category, purchase amount, season, size, and color
- **Shopping behavior:** discount and promo usage, previous purchases, purchase frequency, review rating
- **Fulfillment and payment:** shipping type and payment method

The report identifies 37 missing values in `Review Rating`. The notebook fills missing ratings with the mean rating for the corresponding product category.

## Workflow

### 1. Prepare the data in Python

The notebook loads the CSV with pandas, inspects the schema and summary statistics, checks missing values, and then:

- Fills missing review ratings using each category's average rating.
- Standardizes column names to lowercase snake case.
- Creates `age_group` from customer age.
- Maps purchase frequency labels to an approximate number of days in `purchase_frequency_days`.
- Checks whether `discount_applied` and `promo_code_used` contain the same values, then drops `promo_code_used` when redundant.
- Loads the prepared data into a PostgreSQL table named `customer`.

### 2. Query the data with PostgreSQL

The SQL file includes queries for gender revenue, discounted purchases above average spend, top rated products, shipping comparisons, subscription spending, product discount rates, customer segments, top products within categories, repeat buyer subscription status, and revenue by age group.

### 3. Explore the Power BI dashboard

The dashboard includes summary cards for customer count, average purchase amount, and average review rating, alongside category and age group comparisons. Slicers allow exploration by subscription status, gender, category, and shipping type.

## Selected Result

The project report shows total revenue of **$157,890 from male customers** and **$75,191 from female customers** in the dataset. These are descriptive totals for this dataset and should not be treated as causal findings.

## Getting Started

### Requirements

- Python 3
- Jupyter Notebook
- pandas
- PostgreSQL
- SQLAlchemy and psycopg2 for the notebook's database connection
- Power BI Desktop to open the `.pbix` dashboard

### Run the analysis

1. Clone this repository and open its folder.
2. Install Python dependencies:

   ```bash
   pip install pandas sqlalchemy psycopg2-binary jupyter
   ```

3. Create a PostgreSQL database named `customer_shopping_behavior` (or update the notebook connection settings to use your database).
4. Open `customer_shopping_behavior.ipynb` in Jupyter and run the data loading steps. The notebook expects the CSV in the same folder unless you change the file path.
5. Configure the database connection with your own local credentials. Keep passwords and other secrets out of notebooks committed to GitHub; use environment variables or a local, untracked configuration file.
6. Run the queries in `customer_shopping_behavior.sql` against the loaded `customer` table.
7. Open `customer_shopping_behavior.pbix` in Power BI Desktop to explore the report.

## Repository Layout

```text
.
├── customer_shopping_behavior.csv
├── customer_shopping_behavior.ipynb
├── customer_shopping_behavior.pbix
├── customer_shopping_behavior.pdf
├── customer_shopping_behavior.sql
└── README.md
```

## Notes

- The source data is customer shopping behavior data; follow the dataset's terms and avoid publishing personal or sensitive data without authorization.
- `purchase_frequency_days` is an approximate mapping from frequency labels to days, not an observed transaction interval.
- The notebook and report document analysis choices; results can vary if the source data or cleaning logic changes.

## License

No license is included in the supplied project files. Add a `LICENSE` file if you want to specify reuse terms for your code and other materials. Confirm that the dataset and report can be redistributed before publishing them in a public repository.
