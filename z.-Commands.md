# Commands

> python manage.py runserver 0.0.0.0:8000

http://DjangoGirls-rbuhler.codeanyapp.com:8000


````
VIRTUAL ENVIRONMENT
python3 -m venv myvenv
source myvenv/bin/activate

     INSTALATION
     pip install --upgrade pip
     pip install django~=1.10.0

     MODELS
     python manage.py makemigrations <APP>
     python manage.py migrate <APP>

     SERVER
     python manage.py createsuperuser
     python manage.py startapp <APP>

PORT HANGED
netstat -vanp tcp | grep 8000
lsof -i tcp:8000
kill -9 <PID>
````