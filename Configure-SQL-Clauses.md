## select constant
It is used to generate query that selects from a dummy or virtual table. Some databases also allow SQL to not have FROM keyword.

**Available Placeholders**: columns

**Some examples:**
* Without FROM: `SELECT ${columns}`
* From DUMMY: `SELECT ${columns} FROM DUMMY`
* From DUAL: `SELECT ${columns} FROM DUAL`


## limit
It is used to generate a query that selects the top N rows, without any specific order.

**Available Placeholders:** source, limit

**Some examples**:
* Limit style:   `SELECT * FROM (${source}) t LIMIT ${limit} `
* Top style:   `SELECT TOP ${limit} * FROM (${source})`
* Oracle Rownum style:   `SELECT * FROM (${source}) WHERE ROWNUM <= ${limit}`

## pagination
It is used to generate a pagination query with limit and offset. The result should be ordered.

**Available placeholders**: columns, source, limit, offset, orderby

Some examples:

 * Limit and Offset:

   ```SELECT * FROM (${source}) t ORDER BY ${orderby} LIMIT ${limit} OFFSET ${offset}```

 * Fetch:
   ``` 
   SELECT * FROM (${source}) t 
   ORDER BY ${orderby} 
   OFFSET ${offset} ROWS 
   FETCH NEXT ${limit} ROWS ONLY
   ```

 * ROWNUM:
   ```
   SELECT * 
   FROM (
         SELECT ${columns}, ROWNUM as RNR
         FROM (SELECT * FROM (${source}) t ORDER BY ${orderby}) t
        ) t
   WHERE RNR > ${offset} AND RNR <= ${limit} + ${offset}
   ```