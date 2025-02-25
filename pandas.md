All code below requires the package `pandas`
```python
import pandas as pd
```
# Create DataFrame
**create a DataFrame from a list of lists**
```python
student_data =
[
  [1, 15],
  [2, 11],
  [3, 11],
  [4, 20]
]
pd.DataFrame(student_data, columns=['student_id', 'age'])
```
**create a DataFrame from a dictionary**
```python
data = {'Name': ['Alice', 'Bob', 'Charlie', 'David'], 
        'Age': [25, 30, 22, 28], 
        'City': ['NY', 'LA', 'Chicago', 'Houston']}
pd.DataFrame(data)
```

# Get Summary Statistics
**get the tuple of number of rows and number of columns**
```python
df.shape
```

# Slice DataFrame
## By Index
**Select row by index label**
```python
df.loc[0]
```
**Select multiple rows by index label**
```python
df.loc[[0, 2]]
```
**Select rows by index position (integer-based)**
```python
df.iloc[0]
```
**Select multiple rows by index position**
```python
df.iloc[[0, 2]]
```
**Select a range of rows by index position**
```python
df.iloc[1:3]
```
## By Condition
**Select rows where Age is greater than 25**
```python
df[df['Age'] > 25]
```
**Select rows where City is either NY or LA**
```python
df[df['City'].isin(['NY', 'LA'])]
```
**Select rows based on multiple conditions**
```python
df[(df['Age'] > 23) & (df['City'] != 'Chicago')]
```
## By Query
**Select rows using a query expression**
```python
df.query('Age > 25 and City == "LA"')
```
## By Random Selection
**Select a random sample of rows (e.g., 50% of the DataFrame)**
```python
df.sample(frac=0.5)
```
**Select a specific number of random rows (e.g., 2 rows)**
```python
df.sample(n=2)
```



# Deal With NAs
**inspect rows with NA values**
```python
df[df.isnull().any(axis=1)]
```

**drop NA**
```python
df.dropna()
```
Note: axis = {0 or 'index', 1 or 'columns' where default is 0  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; how = {'any', 'all'}  where default is 'any' 

