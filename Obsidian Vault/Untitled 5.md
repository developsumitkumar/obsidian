```python

from pyspark.sql import SparkSession
from pyspark.sql.functions import avg, col, when

# 1. Initialize a SparkSession
spark = SparkSession.builder \
    .appName("PySparkSample") \
    .master("local[*]") \
    .getOrCreate()

# 2. Create a sample DataFrame
data = [
    ("Alice", "Engineering", 95000),
    ("Bob", "Engineering", 88000),
    ("Charlie", "Sales", 72000),
    ("Diana", "Marketing", 68000),
    ("Eve", "Sales", 81000)
]
columns = ["name", "department", "salary"]
df = spark.createDataFrame(data, columns)

# 3. Add a conditional column (Transformations are immutable)
df_updated = df.withColumn(
    "salary_band",
    when(col("salary") >= 85000, "Senior")
    .otherwise("Mid-Level")
)

# 4. Filter and Aggregate Data
df_filtered = df_updated.filter(col("salary") > 70000)
df_grouped = df_filtered.groupBy("department").agg(
    avg("salary").alias("average_salary")
)

df_grouped.show()

# 5. Run Spark SQL Queries
df_updated.createOrReplaceTempView("employees")
sql_result = spark.sql("""
    SELECT department, COUNT(*) AS headcount
    FROM employees
    GROUP BY department
""")
sql_result.show()

# 6. Stop the SparkSession
spark.stop()

```