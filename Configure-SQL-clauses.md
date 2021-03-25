A SQL dialect file (dialect.yml) is required in a connector type bundle. Configuration instructions are provided within the file. Additional instructions are provided in this wiki for complex clauses.

# `select constant`
`select constant` is used to generate a query that selects from a virtual table. Some databases support a SQL query without the keyword `FROM`.

**Available placeholders**: `columns`

**Examples:**
* Without `FROM`: `SELECT ${columns}`
* From `DUMMY`: `SELECT ${columns} FROM DUMMY`
* From `DUAL`: `SELECT ${columns} FROM DUAL`


# `limit`
`limit` is used to generate a query that selects the top _n_ rows, without any specific order.

**Available placeholders:** `source`, `limit`

**Examples**:
* `LIMTI` style:   `SELECT * FROM (${source}) t LIMIT ${limit} `
* `TOP` style:   `SELECT TOP ${limit} * FROM (${source})`
* Oracle `ROWNUM` style:   `SELECT * FROM (${source}) WHERE ROWNUM <= ${limit}`

# `pagination`
`pagination` is used to generate a pagination query with limit and offset. The result should be ordered.

**Available placeholders**: `columns`, `source`, `limit`, `offset`, `orderby`

**Examples**:

 * `LIMIT` and `OFFSET`:

   ```SELECT * FROM (${source}) t ORDER BY ${orderby} LIMIT ${limit} OFFSET ${offset}```

 * `FETCH`:
   ``` 
   SELECT * FROM (${source}) t 
   ORDER BY ${orderby} 
   OFFSET ${offset} ROWS 
   FETCH NEXT ${limit} ROWS ONLY
   ```

 * `ROWNUM`:
   ```
   SELECT * 
   FROM (
         SELECT ${columns}, ROWNUM as RNR
         FROM (SELECT * FROM (${source}) t ORDER BY ${orderby}) t
        ) t
   WHERE RNR > ${offset} AND RNR <= ${limit} + ${offset}
   ```