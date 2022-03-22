## Description
The identifier setting sections contains configurations for identifiers in queries, such as table and column names. 

## Available properties

1. **characters to escape**: characters that require to be escaped in a string literal. 
2. **escape character**: the character used to escape another character in a String literal. Most common values include " and \
3. **open enquote**: the character used to qualify a table or column name. The default value is ".
4. **close enquote**: the enquote character used to qualify a table or column name. The default value is ".
5. **maximum identifier length**: the maximum number of characters allowed in a table name or column name. The default value is 64
6. **table prefix**: the prefix of the table name that Insights creates. The default value is "arcgis_insights_"

## Default configuration in the Insights base dialect:

```
identifier setting:
  escape character: '"'
  open enquote: '"'
  close enquote: '"'
  maximum identifier length: 64
  table prefix: arcgis_insights_
```