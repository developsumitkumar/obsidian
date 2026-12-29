 Spark gotcha: `df_malformed` only kept 1 row (`106 | Kiran`) instead of the 4 clean rows (`101, 102, 104, 107`), 
 while `df_malformed_withoutschema` kept `103 | Amit | thirty`!**
Let's break down both surprises in your Databricks notebook so everything makes complete sense.

---

1. Why `df_malformed` (First Table) Only Returned 1 Row (`Kiran`)
Look at how you defined `customer_schema` in Cell 2: [1]

python

```
customer_schema = StructType([
    StructField("customer_id", IntegerType(), True),
    StructField("customer_name", StringType(), True),
    StructField("age", IntegerType(), True),
    StructField("city", StringType(), True),
    StructField("corrupt_record", StringType(), True)  # <-- 5th column!
])
```

Use code with caution.

Your CSV file only has **4 columns** (`customer_id,customer_name,age,city`), while `customer_schema` has **5 columns** because you reused the schema containing `corrupt_record`. [1]
In `DROPMALFORMED` mode, Spark does **not** treat `corrupt_record` as a special metadata column (that only works in `PERMISSIVE` mode). Instead, Spark treats `corrupt_record` as a **mandatory 5th CSV column**:

- **Rows 101, 102, 104, 107:** Only have 4 values in the CSV. Since the 5th column (`corrupt_record`) is missing, Spark flags them as malformed (too few columns) and **drops all of your valid rows**!
- **Row 103 (`103,Amit,thirty,Nashik`):** Dropped because `"thirty"` is not an `INT` AND it only has 4 columns.
- **Row 105 (`105,Sameer,29`):** Dropped because it only has 3 columns.
- **Row 106 (`106,Kiran,31,Bangalore,EXTRA`):** Has **5 values**, so `"EXTRA"` accidentally fills the 5th column (`corrupt_record`), making it the _only_ row that matches your 5-column schema!

How to fix `df_malformed`:
Define a separate **4-column schema** (without `corrupt_record`) when using `DROPMALFORMED`:

python
SOLUTION :
```
clean_schema = StructType([
    StructField("customer_id", IntegerType(), True),
    StructField("customer_name", StringType(), True),
    StructField("age", IntegerType(), True),
    StructField("city", StringType(), True)
])
```

Use code with caution.

With `clean_schema`, `df_malformed` will correctly drop rows `103`, `105`, and `106`, and return the **4 valid rows** (`101, 102, 104, 107`).

---

2. Why `df_malformed_withoutschema` (Second Table) Kept `103 | Amit | thirty`
Look at the second table in your screenshot (and the `age` column icon **`ABC`**, meaning `StringType`):

- Because you used `.option("inferSchema", "true")` without providing a schema, Spark scanned the CSV file first to guess the data types.
- When Spark saw `"thirty"` in the `age` column, it inferred `age` as **`StringType`** instead of `IntegerType`!
- Since `age` became a `STRING`, `"thirty"` was no longer a type mismatch—only rows with the wrong number of columns (`105` with 3 columns, and `106` with 5 columns) were dropped, leaving **5 rows**.

---

Quick Summary Table of Your Run

|Run|Schema Used|Why It Behaved That Way|Rows Kept|
|---|---|---|---|
|**`df_malformed`**|5 columns (`customer_schema`)|Treated `corrupt_record` as a 5th CSV column; dropped valid 4-column rows|**1 row** (`106` because of `EXTRA`)|
|**`df_malformed_withoutschema`**|`inferSchema=true` (4 columns)|Inferred `age` as `STRING` due to `"thirty"`; only dropped wrong column counts|**5 rows** (`101, 102, 103, 104, 107`<br>)|