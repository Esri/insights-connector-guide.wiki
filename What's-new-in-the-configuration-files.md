### Insights 2023.1 (April 2023)

The following new property was added to the **sql clause** section of the `dialect.yml` file:
- `alter column to not null`: A clause that modifies an existing column so that it cannot include null values. Accepted parameters are column name (required) and type (optional). <br>
   Example (name only): `alter column to not null: ALTER COLUMN ${name} SET NOT NULL`<br>
   Example (name and type): `alter column to not null: ALTER COLUMN ${name}${type} NOT NULL`



### Insights 2022.3 (November 2022)

**setsql capabilities**

The following new properties were added to the **setsql capabilities** section of the `dialect.yml` file for Snowflake connectors:
- `linestring_geography`: Used to construct linestrings if your dialect supports geography type. 
   Example:
  ` name: linestring_geography`
   `sql: ST_MAKELINE($0, $1)`
- `make_point_geography`: Used to construct points if your dialect supports geography type.
   Example:
   `name: make_point_geography`
   `sql: CASE WHEN $0 BETWEEN -180 AND 180 AND $1 BETWEEN -90 AND 90 THEN ST_POINT($0, $1) END`

**sql functions**

The following new properties can be configured in the **sql functions** section of the `dialect.yml` file:
- `support mixed srids operations`: A Boolean property that determines if the dialect supports spatial operations between different SRIDs. Accepted values are `true `(default) and `false`.
- `support mixed spatial types operations`: A Boolean property that determines if the dialect supports spatial operations between geometries and geographies. Accepted values are `true` and `false` (default).



### Insights 2022.2 (July 2022)

The following new properties were added to the `dialect.yml` file:
* `support full join`: A Boolean property that determines if full join (**All** relationship type) are supported for the database. Accepted values are `true` (default) and `false`.
* `random`: Allows random sampling to be performed when importing data for data engineering. Accepted values are SQL expressions that return a random value between 0 and 1.
