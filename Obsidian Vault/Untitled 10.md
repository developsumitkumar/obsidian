```
customer_id,Name,Age
1,Asha,30
2,Ravi,abc          <- Age is not a number
3,Meena             <- Age column missing
4,John,41,extra     <- one token too many
5,Priya,25
```

All the runs below use the schema `customer_id INT, Name STRING, Age INT`.

### A) PERMISSIVE without a `_corrupt_record` column

```
|1|Asha |30  |
|2|Ravi |NULL|
|3|Meena|NULL|
|4|John |41  |
|5|Priya|25  |
```

Spark keeps all five rows, but you can't tell which ones were bad. Row 2 (`abc` → NULL) and row 3 (missing → NULL) look the same as a customer whose age is genuinely null. In row 4 the extra token `extra` was silently thrown away.

### B) PERMISSIVE with `_corrupt_record STRING` added to the schema

This is the sentence you quoted.

```
|1|Asha |30  |NULL            |
|2|Ravi |NULL|2,Ravi,abc      |
|3|Meena|NULL|3,Meena         |
|4|John |41  |4,John,41,extra |
|5|Priya|25  |NULL            |
```

Spark fills the `_corrupt_record` column in a row only when that row failed to parse. It holds the original raw line, exactly as it appeared in the file. For good rows the column is `NULL`. Row 4 is worth noticing: `Age=41` was parsed fine, but the row is still flagged because the line had the wrong number of fields.

The column works only because the name matches `_corrupt_record`, the default for `columnNameOfCorruptRecord`, and the type is `STRING`. If you rename it, set the option to match.