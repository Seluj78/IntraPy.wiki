To use the `Accreditation Handler`, you must import it first:
```python
from IntraPy.accreditation_handler import accreditation_handler
```

Once imported, Theses functions will be available to you:
* [get_all_accreditations](#get_all_accreditations)
* [get_accreditation_page_number_and_size](#get_accreditation_page_number_and_size)
* [get_accreditation_by_id](#get_accreditation_by_id)

## get_all_accreditations
```python
get_all_accreditations(app_token: str)
# Where app_token is the return value of the init() function
```

This function will return all the accreditations up to `100 * 10` (10 pages of 100. Please make an [issue](https://github.com/Seluj78/IntraPy/issues) if that ever becomes not enough).

The list of accreditations will be returned in a list:
```json
[
   {
      'id':1,
      'name':"XXX",
      'user_id':XXX,
      'cursus_id':XXX,
      'validated':XXX
   },
   {
      'id':2,
      'name':"XXX",
      'user_id':XXX,
      'cursus_id':XXX,
      'validated':XXX
   },
   {
      'id':3,
      'name':"XXX",
      'user_id':XXX,
      'cursus_id':XXX,
      'validated':XXX
   },
   ...
]
```
Of course here the list is formatted but if you execute this:
```python
from IntraPy import IntraPy
from IntraPy.accreditation_handler import accreditation_handler

app_token = IntraPy.init()

print(accreditation_handler.get_all_accreditations(app_token))
```
you'll get something like this:
```json
[{'id': XXX, 'name': "XXX", 'user_id': XXX, 'cursus_id': XXX, 'validated': XXX}, {'id': 2, 'name': "XXX", 'user_id': XXX, 'cursus_id': XXX, 'validated': XXX}, {'id': 3, 'name': "XXX", 'user_id': XXX, 'cursus_id': XXX, 'validated': XXX},...]
```

## get_accreditation_page_number_and_size()
```python
get_accreditation_page_number_and_size(app_token: str, page_number: int, page_size: int)
# Where app_token is the return value of the init() function,
# page_number the page number you want to get
# and page_size the number of accreditations you want per page
```
This function will return to you `page_size` of accreditations from page `page_number`
The list of accreditations will be returned in a list:
```json
[
   {
      'id':1,
      'name':"XXX",
      'user_id':XXX,
      'cursus_id':XXX,
      'validated':XXX
   },
   {
      'id':2,
      'name':"XXX",
      'user_id':XXX,
      'cursus_id':XXX,
      'validated':XXX
   },
   {
      'id':3,
      'name':"XXX",
      'user_id':XXX,
      'cursus_id':XXX,
      'validated':XXX
   },
   ...
]
```
Of course here the list is formatted but if you execute this:
```python
from IntraPy import IntraPy
from IntraPy.accreditation_handler import accreditation_handler

app_token = IntraPy.init()

print(accreditation_handler.get_accreditation_page(app_token, 1, 3))
```
you'll get something like this:
```json
[{'id': XXX, 'name': "XXX", 'user_id': XXX, 'cursus_id': XXX, 'validated': XXX}, {'id': 2, 'name': "XXX", 'user_id': XXX, 'cursus_id': XXX, 'validated': XXX}, {'id': 3, 'name': "XXX", 'user_id': XXX, 'cursus_id': XXX, 'validated': XXX},...]
```
## get_accreditation_by_id()
```python
get_accredidation_by_id(app_token: str, accreditation_id: int)
# Where app_token is the return value of the init() function
# and accredidation_id the id of the accredidation you want to get more info on.
```
This function will return the info on a peculiar `id` you asked for.
The info will be returned on a json form:
```json
{
   'id':ID,
   'name':'NAME',
   'user_id':USER_ID,
   'cursus_id':CURSUS_ID,
   'validated':XXX
}
```
Of course here the list is formatted but if you execute this:
```python
from IntraPy import IntraPy
from IntraPy.accreditation_handler import accreditation_handler

app_token = IntraPy.init()

print(accreditation_handler.get_accreditation_by_id(app_token, 1))
```
you'll get something like this:
```json
{'id': ID, 'name': 'NAME', 'user_id': USER_ID, 'cursus_id': CURSUS_ID, 'validated': XXX}
```