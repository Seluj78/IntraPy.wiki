* [get_all_achievements_with_sort](#get_all_achievements_with_sort)
* [get_all_achievements_with_sort_campus](#get_all_achievements_with_sort_campus)
* [get_all_achievements_with_sort_cursus](#get_all_achievements_with_sort_cursus)


## get_all_achievements_with_sort
```python
get_all_achievements_with_sort(app_token: str, sort: str)
# Where app_token is the token provided by the init() function
# and sort is one of the following sort types:
#id name internal_name kind tier description pedago visible nbr_of_success parent_id image created_at updated_at slug position reward title_id
```

This function will return all the achievements sorted by the `sort` parameter with a list of size `3 * 100` (3 pages of 100. Please make an [issue](https://github.com/Seluj78/IntraPy/issues) if that ever becomes not enough).

The sorted list of achievements will be returned in a list:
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
Of course here the list is formatted but if you execute this:
```python
from IntraPy import IntraPy
from IntraPy.achievement_handler import sort_achievements

app_token = IntraPy.init()

print(sort_achievements.get_all_achievements_with_sort(app_token, SORT_PARAMETER))
```
you'll get something like this:
```json
[   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   ...]
```

## get_all_achievements_with_sort_campus
```python
get_all_achievements_with_sort_campus(app_token: str, sort: str, campus_id: int)
# Where app_token is the token provided by the init() function,
# campus_id the campus id of where you want to get your achievements from
# and sort is one of the following sort types:
#id name internal_name kind tier description pedago visible nbr_of_success parent_id image created_at updated_at slug position reward title_id
```

This function will return all the achievements from a given campus sorted by the `sort` parameter with a list of size `3 * 100` (3 pages of 100. Please make an [issue](https://github.com/Seluj78/IntraPy/issues) if that ever becomes not enough).

The sorted list of achievements will be returned in a list:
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
Of course here the list is formatted but if you execute this:
```python
from IntraPy import IntraPy
from IntraPy.achievement_handler import sort_achievements

app_token = IntraPy.init()

print(sort_achievements.get_all_achievements_with_sort_campus(app_token, SORT_PARAMETER, CAMPUS_ID))
```
you'll get something like this:
```json
[   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   ...]
```

## get_all_achievements_with_sort_cursus
```python
get_all_achievements_with_sort_cursus(app_token: str, sort: str, cursus_id: int)
# Where app_token is the token provided by the init() function,
# cursus_id the cursus id of where you want to get your achievements from
# and sort is one of the following sort types:
#id name internal_name kind tier description pedago visible nbr_of_success parent_id image created_at updated_at slug position reward title_id
```

This function will return all the achievements from a given cursus sorted by the `sort` parameter with a list of size `3 * 100` (3 pages of 100. Please make an [issue](https://github.com/Seluj78/IntraPy/issues) if that ever becomes not enough).

The sorted list of achievements will be returned in a list:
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
Of course here the list is formatted but if you execute this:
```python
from IntraPy import IntraPy
from IntraPy.achievement_handler import sort_achievements

app_token = IntraPy.init()

print(sort_achievements.get_all_achievements_with_sort_cursus(app_token, SORT_PARAMETER, CURSUS_ID))
```
you'll get something like this:
```json
[   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   ...]
```
