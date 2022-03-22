## Description
sql clauses section allows Insights to formulate basic SQL statements for various operations.

Each clause has a set of named variables, and you must reference them in the format of ${named_variable} in your clause.


## Available Clauses

1. **select constant** 

   select one or multiple constant values, such as “SELECT 1” or “SELECT 1, ‘example’”.

   Named variables: columns

   Default sql: `SELECT ${columns}`

2. **limit**
   
   select a limited number of records

   Named variables: columns, source, limit

   Default sql: `SELECT * FROM (${source}) t LIMIT ${LIMIT}`

3. **pagination**

   select a paginated result based on starting index and limit

   Named variables: columns, source, limit, offset, orderby

   Default sql: 
`SELECT * FROM (${source}) t ORDER BY ${orderby} LIMIT {limit} OFFSET ${offset}`


4. **column asc in order by**
   specifies ascending order in the order by clause

   named variables: column

   default sql: `${column} ASC`

5. **column desc in order by**

   specifies descending order in the order by clause

   named variables: column

   default sql: `${column} DESC`

6. **alter table**

   alter table DDL statement

   Named variables: name

   Default sql: `ALTER TABLE ${name}`
 
7. **add constraint**

   Add constraint command used on a created table. 

   Default sql: `ADD CONSTRAINT`

8. **create table**

   Create table DDL statement.
   
   Name variables: name, columns, primaryKeys

   Default value: `CREATE TABLE ${name} (${columns} ${primaryKeys})`

9. **create table as**	
   
   DDL statement for creating a new table from another SQL statement
   
   Named variables: name, sql

   Default sql: `CREATE TABLE ${name} AS ${sql}`



10. **drop table**

    delete an existing table
 
    Named variables: name

    Default sql: `DROP TABLE ${name}`

11. **insert into**

    insert new records into an existing table

    Named variables: name, columns, values

    Default sql: `INSERT INTO ${name} (${columns}) VALUES ${values}`

12. **create attribute index**

    create a new index on one or multiple columns

    Named variables: index, table, columns

    Default sql: `CREATE INDEX ${index} ON ${table} (${columns})`

13. **create spatial index**

    create a new spatial index on a column

    Named variables: index, table, shape

    Default value: None

    Example: `CREATE INDEX ${index} ON ${table} USING GIST (${shape})`

14. **find extent**

    find the extent of a shape column. Result should consist of 4 numeric values, and each value should have an alias from xmin, xmax, ymin and ymax.

    Named variables: shape, source

    Default value: none

    Example: 
```
SELECT MAX("xmax") AS "xmax", MIN("xmin") AS "xmin", MAX("ymax") AS "ymax", MIN("ymin") AS "ymin"
FROM (
  SELECT ST_XMAX(${shape}) AS "xmax", ST_XMIN(${shape}) AS "xmin", ST_YMAX(${shape}) AS "ymax", ST_YMIN(${shape}) AS "ymin"
  FROM (${source}) t
) s
```


15. **find geometry type**

    detect the geometry type of shape columns. Point should return 0, polyline should return 1, polygon should return 2 and multipoint should return 3.
   
    Named variables:  shape, source
   
    Default sql: 
```
SELECT CASE WHEN ST_DIMENSION(${shape}) = 0
       THEN CASE WHEN ST_NPOINTS(${shape}) = 1 THEN 0 ELSE 3 END
       ELSE ST_DIMENSION(${shape}) END as dimension
FROM ${source}
WHERE ${shape} IS NOT NULL
LIMIT 1
```

16. **get spatial reference**

    find the well-known SRID of a shape column. Note that we do not support custom SRID yet. Result should be one numeric value.

    Named variables: shape, source

    Default sql:
`SELECT ST_SRID(${shape}) FROM ${source} WHERE ${shape} IS NOT NULL LIMIT 1`


17. **validate write permission to schema**

     verify if current user has write permission in the specified schema. Write permissions include: CREATE TABLE, INSERT, UPDATE, ALTER. Each database may have different names for these permissions, but you need to make sure the four permissions are included in the verification.

     Note that if this configuration is empty, Insights will perform tentative write operations to verify if the required permission is satisfied.

     Named variables: schema

     Default sql: None

     Example: 
`
SELECT 1 FROM INFORMATION_SCHEMA.OBJECT_PRIVILEGES WHERE OBJECT_TYPE = 'SCHEMA' AND PRIVILEGE_TYPE = 'CREATE TABLE' AND OBJECT_NAME = '${schema}'`

18. **list schemas**

     List all schemas that the current user has write access to. Note that if the configuration is empty, Insights will get all the schemas in the current database, including the ones that the current user does not have write access to.

     Named variables: none

     Default value: none

     Example: 
```
SELECT l.SCHEMA_NAME
FROM INFORMATION_SCHEMA.SCHEMATA l
INNER JOIN INFORMATION_SCHEMA.OBJECT_PRIVILEGES r
ON l.SCHEMA_NAME = r.OBJECT_NAME
WHERE r.OBJECT_TYPE = 'SCHEMA' AND PRIVILEGE_TYPE = 'CREATE TABLE'
```
