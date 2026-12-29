removing duplicates 
retaining latest records 


window = Window.partitionby(emp_id)\
		.orderBy("last_modified").desc()
		
df = df.withColumn("rnk"  row_number() .over (window )

result_df =  df.filter ("rank ) == 1 .drop("rank")




login table = login time / date 
who have loged in 3 or more consecutive days 


with CTE AS(
SELECT emp_id , name 
 LAG (login_date) OVER (PartitionBY login_date ) as previousLogin
 
LAG  (login_date2) OVER (PartitionBY login_date ) as Pre_previousLogin
 
 FROM employees 
 ) t 
 
 SELECT DISTINCT 
 FROM CTE 
 WHERE DATEDIFF(date previousLogin , login ) =1 
 AND DATEDIFF(date Pre_previousLogin , login_date2 ) =2
 
 


