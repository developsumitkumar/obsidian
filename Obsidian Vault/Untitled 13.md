second largest salary 

SELECT salary 
FROM(
SELeCT salary,
dense rank() OVER (ODER BY salary DESC)AS rnk
)
FROM employee
Where rnk = 2;


df_1= df.withColumn("rank",
dence_rank() over (salary))

result_df= df.filter(col("rank"= 2))