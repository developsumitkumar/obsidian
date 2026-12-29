count the frequency of each element 
m=[1,2,2,5,4,3,4,2,8]

SELECT 
numbers
COUNT(*) as N
from m
GROUPBY numbers
ORDERBY numbers