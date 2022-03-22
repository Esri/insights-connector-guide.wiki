## Description
When creating INSERT INTO statement, Insights uses PrepareStatement, so all the values are inserted as parameters, and the corresponding SQL will be represented by placeholders or question marks.

Due to implementation of different drivers, some object types might require a different syntax for a specific database, so this section allows users to configure different syntaxes for the placeholders used in INSERT INTO statement.

Default value for all placeholders is question mark ?

## Available placeholders

1. **integer**
2. **float**
3. **fixed**
4. **string**
5. **date**

   Insights will pass in the value as a Java Date object

6. **timestamp**

   Insights will pass in the value as a long number representing the number of milliseconds since epoch time.

7. **time**

   Insights will pass in the value as a long number representing the number of milliseconds since epoch time.

8. **geometry**

   Insights will pass in geometries as WKB representation. Some drivers allow insertion of WKB into geometry columns as is, while some others require the explicit usage of ST_GEOMFROMWKB function.
