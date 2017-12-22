# Getting Started

To get started, You'll first need to install the package. You can either clone it to have it locally or use the easy way and install it with pip.
To do so, just type `pip install IntraPy` in your favorite terminal.

Once installed, You'll need to create a `settings.ini` file. This file shall be structure like so :
```
[settings]
APP_UID=XXX
APP_SECRET=XXX
```
With the `XXX` replaced by the `UID` and `SECRET` provided by 42.

Once that file is created, simply import the init function from the package
```python
from IntraPy import IntraPy

app_token = IntraPy.init()
````
This function will send a request to `https://api.intra.42.fr/oauth/token` to get the token from the api and return it. It will also write it to a file named `.app_token` so that if init is called later again, it doesnt have to request again a new token but simply use the one in the file.

One you `app_token` received, you can simply start using the functions related to the endpoints.
```python
from IntraPy import IntraPy 
from IntraPy import coalition_handler

app_token = IntraPy.init() 

print(coalition_handler.coalitions_get_scores(app_token))
```
This will print the current scores of all coalitions