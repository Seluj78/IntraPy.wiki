To use the `Accreditation Handler`, you must import it first:
```python
from IntraPy import accreditation_handler
```

Once imported, Theses functions will be available to you:
* [get_all_accreditations](#get_all_accredidations)
* [get_accreditation_page](#get_accreditation_page)
* [get_accreditation_by_id](#get_accreditation_by_id)

### get_all_accreditations [](#){name=get_all_accreditations}
This function will return all the accreditations up to `100 * 10` (10 pages of 100. please make an [issue](https://github.com/Seluj78/IntraPy/issues) if that ever becomes not enough). 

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
from IntraPy import accreditation_handler

app_token = IntraPy.init()

print(accreditation_handler.get_all_accreditations(app_token))
```
you'll get something like this:
```json
[{'id': XXX, 'name': "XXX", 'user_id': XXX, 'cursus_id': XXX, 'validated': XXX}, {'id': 2, 'name': "XXX", 'user_id': XXX, 'cursus_id': XXX, 'validated': XXX}, {'id': 3, 'name': "XXX", 'user_id': XXX, 'cursus_id': XXX, 'validated': XXX},
```

### get_accreditation_page() [](#){name=get_accreditation_page}

### get_accreditation_by_id() [](#){name=get_accreditation_by_id}