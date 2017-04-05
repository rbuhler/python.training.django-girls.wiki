# Commands

> python manage.py runserver 0.0.0.0:8000

http://DjangoGirls-rbuhler.codeanyapp.com:8000


````
VIRTUAL ENVIRONMENT
$ python3 -m venv myvenv
$ source myvenv/bin/activate

PIP AND DJANGO
(myvenv) ~$ pip install --upgrade pip
(myvenv) ~$ pip install django~=1.10.0

PROJECT
(myvenv) ~$ django-admin startproject mysite .

DATA BASE
(myvenv) ~$ python manage.py migrate

APPLICATION
(myvenv) ~$ python manage.py startapp <APP>

APPLICATION DB
(myvenv) ~$ python manage.py makemigrations <APP>
(myvenv) ~$ python manage.py migrate blog <APP>

USER
(myvenv) ~$ python manage.py createsuperuser

SERVER
(myvenv) ~$ python manage.py runserver

MISCELLANEOUS

QUERY SET
$ python manage.py shell

PORT HANGED
netstat -vanp tcp | grep 8000
lsof -i tcp:8000
kill -9 <PID>
````