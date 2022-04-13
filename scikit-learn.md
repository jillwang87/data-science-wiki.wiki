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
## sklearn built-in CV
```python
from sklearn.model_selection import cross_val_score
scores = cross_val_score(model, X, y, scoring="neg_mean_squared_error", cv=10)
```
note: Scikit-Learn's CV features expect a utility function (greater is better) rather than a cost function (lower is better), hence the negative MSE


## Custom CV

```python
from sklearn.model_selection import StratifiedKFold
from sklearn.linear_model import SGDClassifier
from sklearn.base import clone
from sklearn.metrics import roc_auc_score
sgd_clf = SGDClassifier(random_state=0)
skfolds = StratifiedKFold(n_splits=5, random_state=0)

for train_index, test_index in skfolds.split(X_train, y_train):
    clone_clf = clone(sgd_clf)
    X_train_folds = X_train[train_index]
    y_train_folds = y_train[train_index]
    X_test_fold = X_train[test_index]
    y_test_fold = y_train[test_index]
    
    clone_clf.fit(X_train_folds, y_train_folds)
    y_pred = clone_clf.predict(X_test_fold)
    auc = roc_auc_score(y_test_fold, y_pred)
    print(auc)
    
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
# this is an example for a RandomForestRegressor()
param_grid = [
    {'n_estimators': [3, 10, 30], 'max_features': [2, 4, 6, 8]}
    {'bootstrap': [False], 'n_estimators': [3, 10], 'max_features': [2, 3, 4]}
]

forest_reg = RandomForestRegressor()
grid_search = GridSearchCV(forest_reg, param_grid, cv=5, 
                           scoring='neg_mean_squared_error',
                           return_train_score=True)
grid_search.fit(X, y)

# to get best params
grid.search.best_params_

# to get best estimator
grid_search.best_estimator_
```
Explaination: param_grid tells scikit-learn to first evaluate all 3 * 4 = 12 combinations of the hyperparameter values in the first dictionary, then try all 2 * 3 = 6 combinations of hyperparameter values in the second dictionary. In the end, the grid_search will explore 12 + 6 = 18 combinations of hyperparmeter values. 

* Randomized Search: More control over the computing budget you want to allocate to hyperparameter search by setting the number of iterations

# Others
* Clone
Construct a new unfitted estimator with the same parameters.

Clone does a deep copy of the model in an estimator without actually copying attached data. It returns a new estimator with the same parameters that has not been fitted on any data.
```python
sgd_clf = SGDClassifier(random_state=0)
from sklearn.base import clone
sgd_clf.fit(X, y)
cloned_sgd_clf = clone(sgd_clf)
```

