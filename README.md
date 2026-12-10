# SQL Practice: Querying a Model-Car Retailer Database

![model cars](images/model_cars.jpg)

Eight SQL queries against a model-car retailer's database: 122 customers, 326 orders and 110 products across 8 related tables. They are run from Python with `sqlite3` and `pandas.read_sql`, and every query is checked by automated asserts.

![schema](images/Database-Schema.png)

| # | Question | Techniques |
|---|---|---|
| 1 | California customers with credit limit > \$25k | `WHERE … AND` |
| 2 | Non-US customers with "Collect" in their name | `LIKE`, `<>` |
| 3 | Full addresses of customers with a known state | `IS NOT NULL` |
| 4 | Average credit limit by US state | `GROUP BY`, `AVG` |
| 5 | Each customer's orders and statuses | `JOIN` |
| 6 | Top 10 customers by total payments (led by *Euro+ Shopping Channel*, \$715.7k) | `JOIN`, `SUM`, `ORDER BY`, `LIMIT` |
| 7 | Customer–product pairs with 10+ units ordered | 4-table `JOIN … USING`, `HAVING` |
| 8 | Employees in offices with fewer than 5 staff | subquery with `IN` + `GROUP BY … HAVING` |

## Run it

```bash
pip install -r requirements.txt
jupyter notebook index.ipynb
```

*Originally a Flatiron School / Moringa School cumulative SQL lab, completed.*
