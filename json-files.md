# Read First
All code below requires the built-in package `json`,
```python
import json
```
All file path string is recommended to have a prefix `r` to utilize the benefit of a raw string and the use of different rules for interpreting backslash escape sequences.
```python
r'file_name.json
```
# Write

**python dictionary `dict` write to json file `file_name.json`** 
```python
with open('file_name.json', 'w') as f:
    json.dump(dict, f)
```

**pandas data frame `df` write to json file `file_name.json`**
```python
df.to_json('file_name.json')
```
Note: set param orient to 'index' will encode the df row wise, default for Series is 'index', default for DataFrame is 'columns'

# Read

**json file `file_name.json` save to python dictionary `dict`**
```python
with open('file_name.json') as f: 
    dict = json.load(f) 
```

**read json file 'file_name.json' and create a pandas dataframe `df`**
```python
with open('file_name.json') as f:
    df = pd.read_json(f)
```
Note: 'r', the read-only mode is the default mode of `open()`

**read more than one json file in directory 'data' and create a pandas dataframe `df`**
```python
from os import listdir
files_path = list(map(lambda file_name: 'data/' + file_name, listdir('data')))
df = pd.DataFrame([]) # initialize df
for file_path in files_path: 
    with open(file_path) as f:
        df = df.append(pd.read_json(f), ignore_index=True) # ignore index append new json file with unique index
```