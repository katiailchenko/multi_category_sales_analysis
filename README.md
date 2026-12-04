## Multi-category sales analysis

Analysis of international sales data with Python and pandas: data cleaning, sales by category, region, sales channel and time, and business recommendations.

[Open the notebook in Colab](https://colab.research.google.com/drive/1lYcP-OIGaVIEe_qQ7PFLt5uIZo1CKxTX?usp=sharing)

## Tools

Python, pandas, NumPy, matplotlib, seaborn, plotly, Google Colab.

## Data

3 CSV tables:

| Table | Content |
|---|---|
| `events` | orders: dates, priority, country, product, channel, units, price and cost (1,330 rows) |
| `countries` | country directory with region and sub-region (249 rows) |
| `products` | product categories (12 rows) |

## Key findings

- **Totals:** 1,328 orders, revenue 1.70 bln, profit 501 mln, profit margin 29.5%. 45 countries, 12 categories.
- **Categories:** Office Supplies brings the highest revenue. Cosmetics brings the highest profit with almost half the revenue. Meat has high revenue but low profit.
- **Regions:** Europe brings 88.5% of revenue, Asia 5.5%. Southern Europe is the strongest sub-region (33%).
- **Sales channels:** offline 51.2%, online 48.8%. The company does not depend on one channel.
- **Shipping time:** profit does not depend on shipping time (correlation 0.06).
- **Trends:** revenue has no long-term growth or decline.
- **Weekdays:** Sunday has the most orders (207), but the average order on weekends is smaller.
