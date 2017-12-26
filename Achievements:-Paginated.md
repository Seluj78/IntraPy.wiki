* [get_achievements_page_number_and_size](#get_achievements_page_number_and_size)
* [get_achievements_page_number_and_size_campus](#get_achievements_page_number_and_size_campus)
* [get_achievements_page_number_and_size_cursus](#get_achievements_page_number_and_size_cursus)


## get_achievements_page_number_and_size
```python
get_achievements_page_number_and_size(app_token: str, page_number: int, page_size: int)
# Where app_token is the return value of the init() function,
# page_number the page number where you want your achievements from
# And  page_size a number between 1 and 100 of how many achievements you'd like per page
```
This function will return a single page of your choice formatted by a number of achievements.
The return will be in a form of a json list:
```json
[
   {
      'id':ID,
      'name':'NAME',
      'description':'DESCRIPTION',
      'tier':'TIER',
      'kind':'KIND',
      'visible':XXX,
      'image':'IMG',
      'nbr_of_success':XXX,
      'users_url':'USERS_URL',
      'achievements':[

      ],
      'parent':XXX,
      'title':XXX
   },
   {
      'id':ID,
      'name':'NAME',
      'description':'DESCRIPTION',
      'tier':'TIER',
      'kind':'KIND',
      'visible':XXX,
      'image':'IMG',
      'nbr_of_success':XXX,
      'users_url':'USERS_URL',
      'achievements':[

      ],
      'parent':XXX,
      'title':XXX
   },
   {
      'id':ID,
      'name':'NAME',
      'description':'DESCRIPTION',
      'tier':'TIER',
      'kind':'KIND',
      'visible':XXX,
      'image':'IMG',
      'nbr_of_success':XXX,
      'users_url':'USERS_URL',
      'achievements':[

      ],
      'parent':XXX,
      'title':XXX
   },
   ...
]
```
Obviously, here the list is formatted and made specially for this example. If you want a concrete example, try this code:
```python
from IntraPy import IntraPy
from IntraPy.achievement_handler import paginate_achievements

app_token = IntraPy.init()

print(paginate_achievements.get_achievements_page_number_and_size(app_token, 1, 3))
# Which will return the first page containing 3 achievements
```
```json
[   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   ...]
```

## get_achievements_page_number_and_size_campus
```python
get_achievements_page_number_and_size_campus(app_token: str, page_number: int, page_size: int, campus_id: int)
# Where app_token is the return value of the init() function,
# page_number the page number where you want your achievements from,
# page_size a number between 1 and 100 of how many achievements you'd like per page
# and campus_id the campus you'd like to get your achievements from.
```
This function will return a single page of your choice formatted by a number of achievements.
The return will be in a form of a json list:
```json
[
   {
      'id':ID,
      'name':'NAME',
      'description':'DESCRIPTION',
      'tier':'TIER',
      'kind':'KIND',
      'visible':XXX,
      'image':'IMG',
      'nbr_of_success':XXX,
      'users_url':'USERS_URL',
      'achievements':[

      ],
      'parent':XXX,
      'title':XXX
   },
   {
      'id':ID,
      'name':'NAME',
      'description':'DESCRIPTION',
      'tier':'TIER',
      'kind':'KIND',
      'visible':XXX,
      'image':'IMG',
      'nbr_of_success':XXX,
      'users_url':'USERS_URL',
      'achievements':[

      ],
      'parent':XXX,
      'title':XXX
   },
   {
      'id':ID,
      'name':'NAME',
      'description':'DESCRIPTION',
      'tier':'TIER',
      'kind':'KIND',
      'visible':XXX,
      'image':'IMG',
      'nbr_of_success':XXX,
      'users_url':'USERS_URL',
      'achievements':[

      ],
      'parent':XXX,
      'title':XXX
   },
   ...
]
```
Obviously, here the list is formatted and made specially for this example. If you want a concrete example, try this code:
```python
from IntraPy import IntraPy
from IntraPy.achievement_handler import paginate_achievements

app_token = IntraPy.init()

print(paginate_achievements.get_achievements_page_number_and_size_campus(app_token, 1, 3, CAMPUS_ID))
# Which will return the first page containing 3 achievements
```
```json
[   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   ...]
```

## get_achievements_page_number_and_size_cursus
```python
get_achievements_page_number_and_size_cursus(app_token: str, page_number: int, page_size: int, cursus_id: int)
# Where app_token is the return value of the init() function,
# page_number the page number where you want your achievements from
# page_size a number between 1 and 100 of how many achievements you'd like per page,
# and cursus_id the cursus you'd like to get the achivements from
```
This function will return a single page of your choice formatted by a number of achievements.
The return will be in a form of a json list:
```json
[
   {
      'id':ID,
      'name':'NAME',
      'description':'DESCRIPTION',
      'tier':'TIER',
      'kind':'KIND',
      'visible':XXX,
      'image':'IMG',
      'nbr_of_success':XXX,
      'users_url':'USERS_URL',
      'achievements':[

      ],
      'parent':XXX,
      'title':XXX
   },
   {
      'id':ID,
      'name':'NAME',
      'description':'DESCRIPTION',
      'tier':'TIER',
      'kind':'KIND',
      'visible':XXX,
      'image':'IMG',
      'nbr_of_success':XXX,
      'users_url':'USERS_URL',
      'achievements':[

      ],
      'parent':XXX,
      'title':XXX
   },
   {
      'id':ID,
      'name':'NAME',
      'description':'DESCRIPTION',
      'tier':'TIER',
      'kind':'KIND',
      'visible':XXX,
      'image':'IMG',
      'nbr_of_success':XXX,
      'users_url':'USERS_URL',
      'achievements':[

      ],
      'parent':XXX,
      'title':XXX
   },
   ...
]
```
Obviously, here the list is formatted and made specially for this example. If you want a concrete example, try this code:
```python
from IntraPy import IntraPy
from IntraPy.achievement_handler import paginate_achievements

app_token = IntraPy.init()

print(paginate_achievements.get_achievements_page_number_and_size_cursus(app_token, 1, 3, CURSUS_ID))
# Which will return the first page containing 3 achievements
```
```json
[   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   ...]
```