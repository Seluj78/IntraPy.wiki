* [get_all](#get_all)
* [get_all_campus](#get_all_campus)
* [get_all_cursus](#get_all_cursus)


## get_all
```python
get_all(self)
```

This function will return all the achievements up to `3 * 100` (3 pages of 100. Please make an [issue](https://github.com/Seluj78/IntraPy/issues) if that ever becomes not enough).

The list of achievements will be returned in a list:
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
from IntraPy.achievement_handler import achievements

achievements = achievements.Achievements()
print(achievements.get_all())
```
you'll get something like this:
```json
[   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   ...]
```

## get_all_campus
```python
get_all_campus(self, campus_id: int)
# Where campus_id is the id of the campus you want to get all achievements from
```

This function will return all the achievements from a given campus up to `3 * 100` (3 pages of 100. Please make an [issue](https://github.com/Seluj78/IntraPy/issues) if that ever becomes not enough).

The list of achievements will be returned in a list:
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
from IntraPy.achievement_handler import achievements

achievements = achievements.Achievements()
print(achievements.get_all_campus(CAMPUS_ID))
```
you'll get something like this:
```json
[   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   ...]
```

## get_all_cursus
```python
get_all_cursus(self, cursus_id: int)
# Where cursus_id is the id of the cursus you want to get all achievements from
```

This function will return all the achievements from a given cursus up to `3 * 100` (3 pages of 100. Please make an [issue](https://github.com/Seluj78/IntraPy/issues) if that ever becomes not enough).

The list of achievements will be returned in a list:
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
from IntraPy.achievement_handler import achievements

achievements = achievements.Achievements()
print(achievements.get_all_cursus(CURSUS_ID))
```
you'll get something like this:
```json
[   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   ...]
```
