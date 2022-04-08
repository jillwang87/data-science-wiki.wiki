# Categorical Features Transformation
Import
```python
from sklearn.preprocessing import OrdinalEncoder, OneHotEncoder
```

* Ordinal Encoder: Works only for when there are clear ordering of the categories, for instance, "bad", "average", "good", "excellent"
* One Hot Encoder: output is a SciPy sparse matrix as this is more computationally efficient when there exist thousands of categories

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

Sample

```python
class CustomTransformer(BaseEstimator, TransformerMixin):
    def __init__(self, variable=True):
        self.variable = variable
    def fit(self, X, y=None)
        return self
    def transform(self, X, y=None)
        ...
        return ...
custom_transformer = CustomTransformer(variable=False)
transformed_column1 = custom_transformer.transform(df.column1)
```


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

# Evaluation

```python
from sklearn.model_selection import cross_val_score
scores = cross_val_score(model, X, y, scoring="neg_mean_squared_error", cv=10)
```
note: Scikit-Learn's CV features expect a utility function (greater is better) rather than a cost function (lower is better), hence the negative MSE

# Saving Model

Import
```python 
from sklearn.externals import joblib
joblib.dump(model, "model.pkl")
# load
load_model = joblib.load("model.pkl")
```
Notes: you could use python's pickle module, but `sklearn.externals.joblib` is more efficient at serializing large NumPy arrays


# Hyperparameter Tuning
* Grid Search
```python
from sklearn.model_selection import GridSearchCV
```


