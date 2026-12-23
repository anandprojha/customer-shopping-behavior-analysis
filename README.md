# Customer Shopping Behavior Analysis

How can a retail company use shopping data to improve engagement, marketing and product strategy? This project analyses 3,900 purchases using Python, PostgreSQL and Power BI.
![Customer Behavior Dashboard](images/dashboard.png)


## Workflow
1. **Python (pandas):** filled 37 missing review ratings with the category median, renamed columns, created `age_group` and `purchase_frequency_days`, dropped the duplicate `promo_code_used` column.
2. **SQL (PostgreSQL):** answered 10 business questions on revenue, segments, products and subscriptions.
3. **Power BI:** built an interactive dashboard.

## Key findings
- Male customers bring 68% of revenue ($157,890), due to higher numbers rather than higher average spend.
- Subscribers are only 27% of customers and spend about the same per purchase as non-subscribers ($59.49 vs $59.87).
- 80% of customers have more than 10 previous purchases.
- Express orders average $60.48 against $58.46 for Standard.
- Young adults are the highest-revenue age group ($62,143), though the four groups are close.

## Recommendations
- Offer clearer subscriber benefits, especially to repeat buyers who have not subscribed.
- Test whether discounts actually increase sales before expanding them.
- Feature best-selling and top-rated products in campaigns.

## Folders
`data/` dataset, `notebooks/` cleaning, `sql/` queries, `dashboard/` Power BI file, `reports/` problem statement, report and slides.

## How to run
1. `pip install -r requirements.txt`
2. Create a PostgreSQL database named `customer_behavior`.
3. Run the notebook from the `notebooks/` folder.
4. Run `sql/customer_behaviour_analysis.sql`.
