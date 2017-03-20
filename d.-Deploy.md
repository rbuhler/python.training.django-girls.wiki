# [Deploy](https://tutorial.djangogirls.org/en/deploy/)

* [Pythonanyware](https://www.pythonanywhere.com/)
* [Github](https://www.github.com/)
````
$ git init
Initialized empty Git repository in ~/djangogirls/.git/
$ git config --global user.name "Your Name"
$ git config --global user.email you@example.com
````

_.gitignore_
````
*.pyc
*~
__pycache__
myvenv
db.sqlite3
/static
.DS_Store
````
* Pulling our code down on PythonAnywhere
```` 
$ git clone https://github.com/<your-github-username>/my-first-blog.git
````

* Creating a virtualenv on PythonAnywhere
_PythonAnywhere command-line_
````
$ cd my-first-blog

$ virtualenv --python=python3.5 myvenv
$ source myvenv/bin/activate
(myvenv) $  pip install django~=1.10.0
````

* Publishing our blog as a web app

- Web tab
- Add a new web app
- Manual configuration
- Python 3.5
- Next


* Creating the database on PythonAnywhere
````
(mvenv) $ python manage.py migrate
(mvenv) $ python manage.py createsuperuser
````

* Setting the virtualenv
**"Enter the path to a virtualenv"**
````
home/<your-PythonAnywhere-username>/my-first-blog/myvenv/
````

* Configuring the WSGI file
**"WSGI configuration file"**
````
import os
import sys

path = '/home/<your-PythonAnywhere-username>/my-first-blog'  # use your own PythonAnywhere username here
if path not in sys.path:
    sys.path.append(path)

os.environ['DJANGO_SETTINGS_MODULE'] = 'mysite.settings'

from django.core.wsgi import get_wsgi_application
from django.contrib.staticfiles.handlers import StaticFilesHandler
application = StaticFilesHandler(get_wsgi_application())
````

[General Debugging tips on the PythonAnywhere wiki](https://www.pythonanywhere.com/wiki/DebuggingImportError)



