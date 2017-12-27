To use the `Coalition Handler`, you must import it first:
```python
from IntraPy.coalition_handler import coalitions
```

Once imported, Theses functions will be available to you:
* [coalition_get_name](#coalition_get_name)
* [coalitions_get_names](#coalitions_get_names)
* [coalition_get_slug](#coalition_get_slug)
* [coalitions_get_slugs](#coalitions_get_slugs)
* [coalition_get_score](#coalition_get_score)
* [coalitions_get_scores](#coalitions_get_scores)

## coalition_get_name
```python
coalition_get_name(self, coalition: int)
# Where coalition is the coalition id you want to get the name from.
```
The coalition id list changes based on who's first. You'll have to experiment with 0,1,2,3.
This function simply returns a string containing the name of the requested coalition id.
```python
from IntraPy.coalition_handler import coalitions

coalitions = coalitions.Coalitions()
print(coalitions.get_name(COALITION_ID))
```
```
Coalition Name
```

## coalitions_get_names
```python
coalitions_get_names(self)
```
This function will return the coalitions names in a list (Need to figure out the sort)
```
['Coalition Name', 'Coalition Name', 'Coalition Name', 'Coalition Name']
```
```python
from IntraPy.coalition_handler import coalitions

coalitions = coalitions.Coalitions()
print(coalitions.get_names())
```

## coalition_get_slug
```python
coalition_get_slug(self, coalition: int)
# Where coalition is the coalition id you want to get the slug from.
```
The coalition id list changes based on who's first. You'll have to experiment with 0,1,2,3.
This function simply returns a string containing the slug of the requested coalition id.
```python
from IntraPy.coalition_handler import coalitions

coalitions = coalitions.Coalitions()
print(coalitions.get_slug(COALITION_ID))
```
```
coalition_slug
```

## coalitions_get_slugs
```python
coalitions_get_slugs(self)
```
This function will return the coalitions slugs in a list  (Need to figure out the sort)
```
['coalition_name', 'coalition_name', 'coalition_name', 'coalition_name']
```
```python
from IntraPy.coalition_handler import coalitions

coalitions = coalitions.Coalitions()
print(coalitions.get_slugs())
```

## coalition_get_score
```python
coalition_get_score(self, coalition: int)
# Where coalition is the coalition id you want to get the score from.
```
The coalition id list changes based on who's first. You'll have to experiment with 0,1,2,3.
This function simply returns a string containing the score of the requested coalition id.
```python
from IntraPy.coalition_handler import coalitions

coalitions = coalitions.Coalitions()
print(coalitions.get_score(COALITION_ID))
```
```
coalition_score
```

## coalitions_get_scores
```python
coalitions_get_scores(self)
```
This function will return the coalitions scores in a list (Need to figure out the sort)
```
['coalition_score', 'coalition_score', 'coalition_score', 'coalition_score']
```
```python
from IntraPy.coalition_handler import coalitions

coalitions = coalitions.Coalitions()
print(coalitions.get_scores())
```