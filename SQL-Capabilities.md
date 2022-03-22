## Description

sql capabilities section configures the capabilities of the database. Insights depends on the properties in this section to enable/disable certain functionalities, or to formulate more optimized queries. 

All properties are either true or false. 

## Available properties

1. **window functions**

If the database supports window functions or analytical functions, this value should be true

2. **window function in where clause**

If window functions can be used in the where clause, this property should be true

3. **common table expression**

If the database supports common table expression, this property should be true

4. **named parameter in common table expression**

If the database requires every common table expression to have column names in the definition, this property should be true.

5. **floating point numbers in partition by**

If the database supports floating point number in “partition by” clause, this value should be true. If it is false, Insights will cast the value to a “fixed-point” number, such as numeric or decimal.

6. **spatial support**

True if the database has spatial extension or capabilities, and more configuration is required. If you want to disable all spatial related operations, you may configure this property to false.

7. **write back**

True if you want Insights to create temporary tables in your database. This property itself does not guarantee writeback. It will also depends on whether the database user has the permission to create tables.

8. **support primary key constraint**

If the database supports primary key, this property should be true

9. **support alphanumeric indexes**

If the database supports indexes on numbers and strings, this property should be true. If false, Insights will not add the necessary indexes in new tables.

10. **support spatial indexes**

If the database supports spatial indexes, this property should be true. If false, Insights will not attempt to create new spatial index on spatial columns.

11. **support join operation between numbers and strings**

If you want the database to be able to perform join between a numeric and a text field, then this property should be configured to true. Insights will cast the numeric column to text type before the join when it is true.

12. **requires schema in sql**

If you require the materialization queries to contain schema names, this value should be configured to true. When this property is false, new tables will either be saved to the system wide default schema, or materialization will fail.
