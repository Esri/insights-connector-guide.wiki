### Insights 2022.2 (July 2022)

The following new properties were added to the `dialect.yml` file:
* `support full join`: A Boolean property that determines if full join (**All** relationship type) are supported for the database. Accepted values are `true` (default) and `false`.
* `random`: Allows random sampling to be performed when importing data for data engineering. Accepted values are SQL expressions that return a random value between 0 and 1.
