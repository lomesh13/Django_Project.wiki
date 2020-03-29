Welcome to the Django_Project wiki!
-----------------------------------
$ pip install virtualenv
$ virtualenv my_env
$ source my_env/bin/activate
$ deactivate

Installing Django with pip
--------------------------
$ pip install Django
$ pip install Django==<version>

>>> import django
>>> django.get_version()

Creating your first project
----------------------------
$ django-admin startproject mysite

project structure
mysite/  
     manage.py  
     mysite/   
        __init__.py   
        settings.py
        urls.py
        wsgi.py
$ cd mysite
$ python manage.py migrate

Start the development server by typing the following command from your project's root folder:
$ python manage.py runserver