find the highest paid employee in each department

Select emp_id
Rank() over (partition by salary ) as rn 
from 
employee 
where rn=1