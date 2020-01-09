# Welcome to the django-simple-sso wiki

## How to :  
install django-simple-sso package on both side,  
  
`pip install django-simple-sso`  
or install from release package  
`pip install https://github.com/karmael/django-simple-sso/archive/0.15.1.tar.gz`  

## On server side :  
we need to add the application name inside the **INSTALLED_APPS**  
```
INSTALLED_APPS = [
    ...,
    'simple_sso.sso_server',  
]
```
add django-simple-sso config to django settings file
```
SSO_SSO_AUTH_VIEW_NAME = 'login'
```
Migrate database,  
`$ python manage.py migrate`  
Start a python shell to configure sso **private_key**, **server_key** and **consumer_name**  
`$ python manage.py shell`
```
>>> from from simple_sso.sso_server.models import Token, Consumer
>>> Consumer.objects.create(public_key='your_application_public_key',private_key='your_application_private_key', name='your_application_name')
```  
Add simple sso url to project main **url.py**  
```
...
from simple_sso.sso_server.server import Server


test_server = Server()

urlpatterns += [
    ...,
    path('server/', include(test_server.get_urls())),
    ...,
]
...
```
  
## On client side :  
Add django-simple-sso config on django **settings.py**
```
SSO_PRIVATE_KEY = 'Your Private Key'
SSO_PUBLIC_KEY = 'Your Public Key'
SSO_SERVER = 'SSO SERVER URL' # ex: http://example.com/server/ depends on path defined on server
SSO_HOME_REDIRECT = '/'
SSO_DASHBOARD_REDIRECT = 'dashboard'
```  
Add client url path to **urls.py**
```
...
from simple_sso.sso_client.client import Client

test_client = Client(settings.SSO_SERVER, settings.SSO_PUBLIC_KEY, settings.SSO_PRIVATE_KEY)

urlpatterns += [
    ...,
    path('client/', include(test_client.get_urls())),
    ...,
]
...
```
edit your **/etc/hosts** file, add new hostname and point to **client ip address**