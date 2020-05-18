## Sql queries

- General tip: Execute 2 queries simultaneously and check what their batch percentages are, to compare them.
- Some WHERE conditions prevent seek and cause scans, for example starting with a wildcard
 - '%ali%' or using a function where MONTH(transactionDate)
 - 'ali%' is better.

- sargability

# Table expressions:
 - derived table
 - common table expressions (CTEs)
 - views (layer of abstraction between user and data)
 - inline table-valued function

## Derived tables

```
select <outer query column>
from (select <inner query column>
    from <table source>) as <derived table alias>
```


## CTEs


# Table Expression vs Temp tables
| Table Expr | Temp Tables |
|------|------|
|One off query (no writing to disc) | Persisting results for optimization
|Best with small data | Best with large data (large table, multiple interactions)
| | Best if statistics required
