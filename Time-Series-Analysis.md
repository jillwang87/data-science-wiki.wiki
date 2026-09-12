# Basics
## Simple Linear Regression with Ordinary Least Squares
One advantage linear regression has over more complicated algorithms is that the models it creates are explainable
`target = weight_1 * feature_1 + weight_2 * feature_2 + ... + bias`

## Basic Terminology 
* **Stationary**: statistical property where the mean, variance, and autocorrelation are constant over time
* **Trend**: long-term rise or fall in values
* **Seasonality**: variations associated with specific calendar times, occurring at a regular interval less than a year
* **Cyclicality**: variations without a fixed time length, occurring in periods of greater or less than one year
* **Autocorrelation**: degree of linear similarity between current and lagged values

# Python
## Read Dataset from CSV
Time Series datetime with date as X
```python
import pandas as pd
df = pd.read_csv(path, index_col='date', parse_dates=['date'])
```

## Creating a time-step feature (time dummy)
Time-step features let you model time dependence. A series is time-dependent if its values can be predicted from the time they occurred.
```python
import numpy as np
df['time'] = np.arange(len(df.index))
```
Note: numpy.arange() returns evenly spaced values within a given interval.

## Lag features
To create a 1-step lag feature with .shift()
```python
df['lag_1'] = df[col].shift(1)
```
Linear regression with a lag feature produces the model:
`target = weight * lag + bias`
Do this to see if there is a correlation between Y and the lag feature. Lag features let you model **serial dependence**. A time series has serial dependence when an observation can be predicted from previous observations.

## Fitting a linear regression model with scikit-learn
```python
from sklearn.linear_model import LinearRegression
X = df.loc[:, ['time']] # all rows on multiple column labels, in this case only one
X.dropna(inplace=True) # drop missing values; we can also do backfilling
Y = df.loc[:, 'response_var'] # all rows on multiple column labels, on only one variable
model = LinearRegression()
model.fit(X,y)
y_pred = pd.Series(model.predict(X), index=X.index)
```