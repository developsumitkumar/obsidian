input : 1234567 
1 
output : 1726354

i 1
j 

```python
def convert_string(n):
	s = str(abs(n))
	
	i, j= 0 , len(s) -1
	
	result=[]
	
	while i<=j:
	
		result.append(s[i]) //1
		if i != j:
		result.append(s[j])
		i +=1
		j +=1
	output="".join

```