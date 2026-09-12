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

## Statistics in python
[statsmodels.tsa](https://www.statsmodels.org/stable/tsa.html#module-statsmodels.tsa) contains model classes and functions that are useful for time series analysis. Basic models include univariate autoregressive models (AR), vector autoregressive models (VAR) and univariate autoregressive moving average models (ARMA). Non-linear models include Markov switching dynamic regression and autoregression. It also includes descriptive statistics for time series, for example autocorrelation, partial autocorrelation function and periodogram, as well as the corresponding theoretical properties of ARMA or related processes. It also includes methods to work with autoregressive and moving average lag-polynomials. Additionally, related statistical tests and some useful helper functions are available.

## Fitting a model with python
### Read Dataset from CSV
Time Series datetime with date as X
```python
import pandas as pd
df = pd.read_csv(path, index_col='date', parse_dates=['date'])
```

### Creating a time-step feature (time dummy)
Time-step features let you model time dependence. A series is time-dependent if its values can be predicted from the time they occurred.
```python
import numpy as np
df['time'] = np.arange(len(df.index))
```
Note: numpy.arange() returns evenly spaced values within a given interval.

### Lag features
To create a 1-step lag feature with .shift()
```python
df['lag_1'] = df[col].shift(1)
```
Linear regression with a lag feature produces the model:
`target = weight * lag + bias`
Do this to see if there is a correlation between Y and the lag feature. Lag features let you model **serial dependence**. A time series has serial dependence when an observation can be predicted from previous observations.

# Trend
## Moving Average Plot
```python
moving_average = df.rolling(
    window=365,       # 365-day window (daily window)
    center=True,      # puts the average at the center of the window
    min_periods=183,  # minimum number of observations in window required to have a value
).mean()              # compute the mean (could also do median, std, min, max, ...)
```

### Fitting a linear regression model with scikit-learn
```python
from sklearn.linear_model import LinearRegression
X = df.loc[:, ['time']] # all rows on multiple column labels, in this case only one
X.dropna(inplace=True) # drop missing values; we can also do backfilling
Y = df.loc[:, 'response_var'] # all rows on multiple column labels, on only one variable
model = LinearRegression()
model.fit(X,y)
y_pred = pd.Series(model.predict(X), index=X.index)
```


### DeterministicProcess
```python
from statsmodels.tsa.deterministic import DeterministicProcess

dp = DeterministicProcess(
    index=df.index,  # dates from the training data
    constant=True,   # dummy feature for the bias (y_intercept)
    order=1,         # the time dummy (trend)
    drop=True,       # drop terms if necessary to avoid collinearity
)
# `in_sample` creates features for the dates given in the `index` argument
X = dp.in_sample()
X_forecast = dp.out_of_sample(steps=90)
model = LinearRegression()
model.fit(X, y)
y_pred = pd.Series(model.predict(X), index=X.index)
```
High-order polynomials are generally not well-suited to forecasting. Terms like these tend to diverge rapidly outside of the training period making forecasts very unreliable.
