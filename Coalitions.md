To use the `Coalition Handler`, you must import it first:
```python
from IntraPy.coalition_handler import coalitions
```

Once imported, Theses functions will be available to you:
* [Coalitions.coalition_get_name](#Coalitions.coalition_get_name)
* [Coalitions.coalitions_get_names](#Coalitions.coalitions_get_names)
* [Coalitions.coalition_get_slug](#Coalitions.coalition_get_slug)
* [Coalitions.coalitions_get_slugs](#Coalitions.coalitions_get_slugs)
* [Coalitions.coalition_get_score](#Coalitions.coalition_get_score)
* [Coalitions.coalitions_get_scores](#Coalitions.coalitions_get_scores)

## Coalitions.coalition_get_name
```python
coalition_get_name(self, coalition: int)
# Where coalition is the coalition id you want to get the name from.
```
The coalition id list changes based on who's first. You'll have to experiment with 0,1,2,3.
This function simply returns a string containing the name of the requested coalition id.
```python
from IntraPy import IntraPy
from IntraPy import coalition_handler

app_token = IntraPy.init()

print(coalition_handler.coalition_get_name(app_token, ID))
```
```
Coalition Name
```

## Coalitions.coalitions_get_names
```python
coalitions_get_names(self)
```
This function will return the coalitions names in a list (Need to figure out the sort)
```
['Coalition Name', 'Coalition Name', 'Coalition Name', 'Coalition Name']
```

## Coalitions.coalition_get_slug
```python
coalition_get_slug(self, coalition: int)
# Where coalition is the coalition id you want to get the slug from.
```
The coalition id list changes based on who's first. You'll have to experiment with 0,1,2,3.
This function simply returns a string containing the slug of the requested coalition id.
```python
from IntraPy import IntraPy
from IntraPy import coalition_handler

app_token = IntraPy.init()

print(coalition_handler.coalition_get_slug(app_token, ID))
```
```
coalition_slug
```

## Coalitions.coalitions_get_slugs
```python
coalitions_get_slugs(self)
```
This function will return the coalitions slugs in a list  (Need to figure out the sort)
```
['coalition_name', 'coalition_name', 'coalition_name', 'coalition_name']
```

## Coalitions.coalition_get_score
```python
coalition_get_score(self, coalition: int)
# Where coalition is the coalition id you want to get the score from.
```
The coalition id list changes based on who's first. You'll have to experiment with 0,1,2,3.
This function simply returns a string containing the score of the requested coalition id.
```python
from IntraPy import IntraPy
from IntraPy import coalition_handler

app_token = IntraPy.init()

print(coalition_handler.coalition_get_score(app_token, ID))
```
```
coalition_score
```

## Coalitions.coalitions_get_scores
```python
coalitions_get_scores(self)
```
This function will return the coalitions scores in a list (Need to figure out the sort)
```
['coalition_score', 'coalition_score', 'coalition_score', 'coalition_score']
```

