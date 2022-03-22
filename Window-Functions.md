## Description

This section configures the SQL syntaxes for window functions used in Insights.

## Available functions
**1. row number**
```
- name: row number
  sql: ROW_NUMBER() OVER(ORDER BY $0)
  
  # $0 is comma separated column names
```

**2. partitioned row number**
```
- name: partitioned row number
  sql: ROW_NUMBER() OVER(PARTITION BY $0 ORDER BY $1)

# $0 is comma separated column names
# $1 is comma separated column names
```

**3. average over**

```
- name: average over
  sql: AVG($0) OVER()
  
  # $0 is name of the column that needs to be averaged
```

**4. partitioned average over**
```
- name: partitioned average over
  sql: AVG($0) OVER(PARTITION BY $1)

# $0 is the name of column to be averaged
# $1 is comma-separated column names
```

**5. count over**
```
- name: count over
  sql: COUNT($0) OVER()

  # $0 is the name of column to be counted
```

**6. sliding average**
```
- name: sliding average
  sql: AVG($0) OVER(ORDER BY $1 ROWS BETWEEN $2 PRECEDING AND $3 following)

# $0 is the name of column to be averaged
# $1 is comma-separated column names
# $2 is an integer
# $3 is an integer
```

**7. partitioned sliding average**
```
- name: partitioned sliding average
  sql: AVG($0) OVER(PARTITION BY $1 ORDER BY $2 ROWS BETWEEN $3 PRECEDING AND $4 following)

# $0 is the name of column to be averaged
# $1 is comma-separated column names
# $2 is comma-separated column names
# $3 is an integer
# $4 is an integer
```

**8. partitioned sum over**
```
- name: partitioned sum over
  sql: SUM($0) OVER(PARTITION BY $1)
  
# $0 is name of the column to be summed
# $1 is comma-separated column names
```

**9. sum over**
```
- name: sum over
  sql: SUM($0) OVER()
  
  # $0 is name of the column to be summed
```

**10. lag over**
```
- name: lag over
  sql: LAG($0) OVER(ORDER BY $1)

# $0 is name of the column
# $1 is comma-separated columns
```
