employee_id department salary joining_date 1 IT 50000 2026-01-10 2 IT 60000 2026-01-20 3 HR 40000 2026-01-15 4 IT 70000 2026-02-05 5 HR 45000 2026-02-12 6 HR 55000 2026-03-08 7 IT 65000 2026-03-15

SCD_2
upsert with source and target data  frames 

```python 
target = deltatable.empname(spark, "silver.empSCD")

	source_df= spark.create

current= target.todf().filter("is_active= true")
changed= source.df.alias("s")
		.join(current.alias("t"), emp_id, "left")
		.filter("")

```












-- cumulutive sum (dept)

```sql 

```
