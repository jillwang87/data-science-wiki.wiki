# Feature Scaling

Import
```python
from sklearn.preprocessing import StandardScaler, MinMaxScalar
```

* Min-max scaling (normalization): MinMaxScaler()
* Standardization: StandardScalar()


# Custom Transformers
Implement the following three methods
* `fit()`
* `transform()`
* `fit_transform()`

Import
```python
from sklearn.base import BaseEstimator, TransformerMixin
```

Adding the following as a base class
* `TransformerMixin`: getting fit_transform() for free as long as fit() and transform() are defined
* `BaseEstimator`: avoid *args and **kargs to get two extra methods get_params() and set_params() that is useful for automatic hyperparameter tuning


# Pipelines
Import

```python
from sklearn.pipeline import Pipeline
```

sample
```python
pipeline = Pipeline([
    ('imputer', SimpleImputer(strategy="median")),
    ...
])
transformed_df = pipeline.fit_transform(df)
```





