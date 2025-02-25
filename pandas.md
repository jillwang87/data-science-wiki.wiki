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
**get the tuple of number of rows and number of columns**
```python
df.shape
```
**get row `0` from pandas data frame `df`**
```python
df.loc[0]
```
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

