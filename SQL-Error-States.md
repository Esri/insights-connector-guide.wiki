## Description

Databases and JDBC drivers usually return different error codes for different errors. To help Insights display the correct error messages, this section needs to be configured.

Usually you may find the error codes for the database in their documentation, for example Postgres publishes their error codes here: https://www.postgresql.org/docs/10/errcodes-appendix.html

## Available Errors
1. invalid datetime format
2. datetime overflow
3. query cancelled
4. connection failed
5. cannot connect now

## default settings
```
sql error states:
  invalid datetime format: 22007
  datetime overflow: 22008
  query cancelled: 57014
  connection failed: 08001
  cannot connect now: 57P03
```