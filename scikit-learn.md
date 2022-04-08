# Custom Transformers
Implement the following three methods
* `fit()`
* `transform()`
* `fit_transform()`

Adding the following as a base class
* `TransformerMixin`: getting fit_transform() for free as long as fit() and transform() are defined
* `BaseEstimator`: avoid *args and **kargs to get two extra methods get_params() and set_params() that is useful for automatic hyperparameter tuning
