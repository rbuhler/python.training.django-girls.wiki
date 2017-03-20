# [Your first Django project!](https://tutorial.djangogirls.org/en/django_start_project/)

- [Geek Girls Carrots ](https://tutorial.djangogirls.org/en/django_start_project/)
- [Free Django Tutorial](http://django-marcador.keimlink.de/)

* Start a new project
````
(myvenv) ~/djangogirls$ django-admin startproject mysite .
````

* Change Settings

| settings.py                                        |
|----------------------------------------------------|
| **TIME_ZONE** = 'America/Sao_Paulo'                |
| **ALLOWED_HOSTS** = \['127.0.0.1', '.pythonanywhere.com'\] |
| **STATIC_URL** = '/static/'                        |
| **STATIC_ROOT** = os.path.join(BASE_DIR, 'static') |

* Create a DB
````
(myvenv) ~/djangogirls$ python manage.py migrate
````

* Start a Webserver
````
(myvenv) ~/djangogirls$ python manage.py runserver
or
(myvenv) ~/djangogirls$ python manage.py runserver 0:8000
````

