* [filter](#filter)
* [campus_with_filter](#campus_with_filter)
* [campus_with_cursus](#campus_with_cursus)


## filter
```python
filter(self, filter_name: str, filter_value: str)
# Where filter is one of the following filter types:
#id name internal_name kind tier description pedago visible nbr_of_success parent_id image created_at updated_at slug position reward title_id
# and filter_value the value of the filter you want to apply
```

This function will return all the achievements filtered by the `filter` parameter with a list of size `3 * 100` (3 pages of 100. Please make an [issue](https://github.com/Seluj78/IntraPy/issues) if that ever becomes not enough).

The filtered list of achievements will be returned in a list:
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
print(achievements.filter(FILTER_NAME, FILTER_VALUE))
```
you'll get something like this:
```json
[   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   ...]
```

## campus_with_filter
```python
campus_with_filter(self, filter_name: str, filter_value: str, campus_id, int)
# Where filter is one of the following filter types:
#id name internal_name kind tier description pedago visible nbr_of_success parent_id image created_at updated_at slug position reward title_id
# filter_value the value of the filter you want to apply and campus_id the campus id you want to get the achievements from
```

This function will return all the achievements from a given campus filtered by the `filter` parameter with a list of size `3 * 100` (3 pages of 100. Please make an [issue](https://github.com/Seluj78/IntraPy/issues) if that ever becomes not enough).

The filtered list of achievements will be returned in a list:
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
print(achievements.filter(FILTER_NAME, FILTER_VALUE, CAMPUS_ID))
```
you'll get something like this:
```json
[   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   ...]
```

## cursus_with_filter
```python
cursus_with_filter(self, filter_name: str, filter_value: str, cursus_id, int)
# Where filter is one of the following filter types:
#id name internal_name kind tier description pedago visible nbr_of_success parent_id image created_at updated_at slug position reward title_id
# filter_value the value of the filter you want to apply and cursus_id the cursus id you want to get the achievements from
```


This function will return all the achievements from a given cursus filtered by the `filter` parameter with a list of size `3 * 100` (3 pages of 100. Please make an [issue](https://github.com/Seluj78/IntraPy/issues) if that ever becomes not enough).

The filtered list of achievements will be returned in a list:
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
print(achievements.filter(FILTER_NAME, FILTER_VALUE, CURSUS_ID))
```
you'll get something like this:
```json
[   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   { 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   },   ...]
```