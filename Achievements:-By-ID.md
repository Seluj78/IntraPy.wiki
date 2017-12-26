## get_achievement_by_id
```python
get_achievement_by_id(app_token: str, achievement_id: int):
# Where app_token is the return value of the init() function
# and achievement_id the id of the wanted achievement
```
This function will return to you in a json form all the info on the achievement corresponding the given achievement id.
```json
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
   }
```
Of course here the list is formatted but if you execute this:
```python
from IntraPy import IntraPy
from IntraPy.achievement_handler import achievement_by_id

app_token = IntraPy.init()

print(achievement_by_id.get_achievement_by_id(app_token, ACHIEVEMENT_ID))
```
you'll get something like this:
```json
{ 'id':ID, 'name':'NAME', 'description':'DESCRIPTION', 'tier':'TIER', 'kind':'KIND', 'visible':XXX, 'image':'IMG', 'nbr_of_success':XXX, 'users_url':'USERS_URL', 'achievements':[ ], 'parent':XXX, 'title':XXX   }
```
