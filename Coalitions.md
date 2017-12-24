To use the `Coalition Handler`, you must import it first:
```python
from IntraPy import coalition_handler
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
coalition_get_name(app_token: str, coalition: int)
# Where app_token is the return value of the init() function
# and coalition the coalition id you want to get the name from.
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

## coalitions_get_names
```python
coalitions_get_names(app_token: str)
# Where app_token is the return value of the init() function
```
This function will return the coalitions names in a list in the ascending order based on points
```
['Coalition Name', 'Coalition Name', 'Coalition Name', 'Coalition Name']
```

## coalition_get_slug
```python
coalition_get_slug(app_token: str, coalition: int)
# Where app_token is the return value of the init() function
# and coalition the coalition id you want to get the slug from.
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

## coalitions_get_slugs
```python
coalitions_get_slugs(app_token: str)
# Where app_token is the return value of the init() function
```
This function will return the coalitions slugs in a list in the ascending order based on points
```
['coalition_name', 'coalition_name', 'coalition_name', 'coalition_name']
```

## coalition_get_score
```python
coalition_get_score(app_token: str, coalition: int)
# Where app_token is the return value of the init() function
# and coalition the coalition id you want to get the score from.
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

## coalitions_get_scores
```python
coalitions_get_scores(app_token: str)
# Where app_token is the return value of the init() function
```
This function will return the coalitions scores in a list in the ascending order based on points
```
['coalition_score', 'coalition_score', 'coalition_score', 'coalition_score']
```

