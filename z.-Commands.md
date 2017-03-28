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

PORT HANGED
netstat -vanp tcp | grep 8000
lsof -i tcp:8000
kill -9 <PID>

MODELS
python manage.py makemigrations <APP>
python manage.py migrate <APP>

from facts.models import Product
from facts.models import NutriFact
from facts.models import NutriTable
````