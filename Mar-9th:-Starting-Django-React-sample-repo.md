The reason for creating this sample repo, is because we’re planning on creating a full-stack application using React + Django. However I only have experience creating full-stack apps using JS/React + Node/Express and so I first completed a tutorial on creating an app using exclusively Django, to get a foundational feel on using Python and Django when I have no previous experience in either.

I’ll be using the below resource to guide me in this endeavor:

[[Using React with Django to create an app: Tutorial - LogRocket Blog](https://blog.logrocket.com/using-react-django-create-app-tutorial/)](https://blog.logrocket.com/using-react-django-create-app-tutorial/)

<aside>
💡 One main advantage to using both of these frameworks, according to LogRocket is: This architecture, which separates the frontend from the backend, allows a better decoupling of both interfaces so that teams can develop in their respective domains completely independently.

It also enables multiple client apps to interact with the same API, while ensuring data integrity and business rules, and a variety of user interfaces.

On the other hand, two different projects generate even more work: two separate deployments, two environments to configure, etc. One way to simplify this is to use Django’s own capabilities to serve static files. After all, the frontend is nothing more than a set of files of this type.

</aside>

## Step 1 + 2) Setting up Python + Django

Thankfully, since I’ve already gone through the extensive Django tutorial this step was a breeze

I created a new project dir named `django_react_tutorial` and within that directory ran the command `python -m venv logrocket_env` following the convention in the tutorial. For science, I deleted that `venv` and created another one with the command `python -m venv sample_env` and noticed that i got the same exact thing. So I went back and used the logrocket one.

Following that, I activated my venv running `source ./logrocket_env/bin/activate`

## Step 3) Setting up Django

Since we activated our `venv` we need to install django along with two other dependencies using the following command:

```python
pip install django djangorestframework django-cors-headers
```

Let’s break this down a bit:

- [[Django REST Framework](https://www.django-rest-framework.org/)](https://www.django-rest-framework.org/) is a powerful and flexible toolkit for building Web APIs
- `[django-cors-headers](https://github.com/adamchainz/django-cors-headers)` is an app for handling the server headers required for CORS. **I would assume this is similar to the Express `cors()` middleware**

These two dependencies are useful when we try to access the API from a different app, ie. React

It looks like we’ll also make use of two other Django built-in features that I used extensively in my previous tutorial: `django-admin` and `manage.py`.

- `django-admin` is Django’s automatic admin interface.
- `[manage.py](http://manage.py)` is a script that will help us manage our DB, create tables from our models, handle migrations and create our project

<aside>
💡 Before all of this, I had already created a repo for this project so I followed the steps outlines in the [[GitHub docs to add the remote to my local project](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github), rebase from the remote, and then finally pushed my changes.

</aside>

Finally we can start the project, by running the following command:

```python
django-admin startproject django_react_proj
```

This creates the actual project directory that we’ll be using. I am a bit confused as to the folder hierarchy for my project since it currently looks like this:

![Screenshot 2023-03-09 at 1.46.30 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6d56bdf4-0d4c-4006-8e16-16e92e4e7264/Screenshot_2023-03-09_at_1.46.30_PM.png)

So I guess we’ll see if we run into problems, also maybe check out the final product repo LogRocket has (if they have one) to double check how this should look.

Next we add our dependencies to the `INSTALLED_APP` array within the `django_react_proj/settings.py` file and add the middleware to the `MIDDLEWARE` array as well:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'corsheaders',
    'students'
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.common.CommonMiddleware',
]

....
CORS_ORIGIN_ALLOW_ALL = True
```

# COMPLETELY CHANGING COURSE

So, I actually decided to not continue the LogRocket tutorial because 1) It would be a bit more complex on the react side, and I don’t necessarily need such “complex” react functionality here. 2) I just need a sample repo where I have Django and React, and I read comments on it that said the project was unnecessarily bloated. So instead I’ll be continuing with [[Digital Ocean’s tutorial: Building a Todo App using Django and React](https://www.digitalocean.com/community/tutorials/build-a-to-do-application-using-django-and-react)](https://www.digitalocean.com/community/tutorials/build-a-to-do-application-using-django-and-react)

## Step 1) Setting up the backend

This time around we don’t use `python -m venv etc` we use `pipenv` which is said to be similar to `npm` in that is a dependency manager for Python projects. 

From there I’ll just share the commands I ran in order:

1. `mkdir django-todo-react` to make the directory
2. `cd django-todo-react` cd into directory
3. `pip install pipenv` install pipenv
4. `pipenv shell` which activates a new virtual enviornment, I guess replacing the `activate source ....` command I’ve been used to using
5. `pipenv install django` install django
6. `django-admin startpriject backend` create the actual project using `django-admin`
7. `cd backend` cd into backend
8. `python manage.py startapp todo` start a new application called todo
9. `python manage.py migrate` run migrations
10. `python manage.py runserver` start the server!

**************Registering the `todo` App**

Need to add the app to our `backend/settings.py` file the same we’ve been doing before. After we add it to the `INSTALLED_APPS` array, we move onto defining the `Todo` Model in our `todo/models.py` file. We’ll start with 3 properties on our `Todo` class and then a `__str__(self)` method so that we can return the stringified version of the `title` property.

```python
#todo/models.py

from django.db import models

# Create your models here.

class Todo(models.Model):
    title = models.CharField(max_length=120)
    description = models.TextField()
    completed = models.BooleanField(default=False)

    def _str_(self):
        return self.title
```

Since we created a Model, we need to track that changes by running the command:

```python
python manage.py makemigrations todo
```

To save the changes and then run:

```python
python manage.py migrate todo
```

To actually run the migrations in our DB, which is the default `sqlite`.

Now we need to register our `Todo` Model within Django’s admin interface in the `todo/admin.py` file:

```python
from django.contrib import admin
from .models import Todo

class TodoAdmin(admin.ModelAdmin):
    list_display = ('title', 'description', 'completed')

# Register your models here.

admin.site.register(Todo, TodoAdmin)
```

After we applied the migration, we create a superuser so that we can access the admin interface Django has. 

## Step 2) Setting up the APIs

So very similary to the LogRocket tutorial, we’ll also be using `djangorestframework` and `django-cors-headers` for our project. I will say, this tutorial does  A LOT less explaining on the dependecies and why we’re using them.

```python
pipenv install djangorestframework django-cors-headers
```

Then we add them to the `INSTALLED_APPS` list and in `MIDDLEWARE` and add the following to the end of the settings file:

```python
CORS_ORIGIN_WHITELIST = [
     'http://localhost:3000'
]
```

This will prevent any errors we could see associated with CORS rules. Here we whitelist port:3000 which is where our React front end app will be served out of. 

******************Creating `serializers`: Are needed to convert model instances to JSON so that frontend can work with the received data**

I created a `[serializers.py](http://serializers.py)` file and ended up looking like this:

```python
from rest_framework import serializers
from .models import Todo

class TodoSerializer(serializers.ModelSerializer):
    class Meta:
        model = Todo
        fields = ('id', 'title', 'description', 'completed')
```

This code specifies the model to work with and the fields to be converted to JSON.

************************************Creating the View:************************************ 

```python
#todo/views.py

from django.shortcuts import render
from rest_framework import viewsets
from .serializers import TodoSerializer
from .models import Todo

# Create your views here.

class TodoView(viewsets.ModelViewSet):
    serializer_class = TodoSerializer
    queryset = Todo.objects.all()
```

The `viewsets` base class provides the implementation for CRUD operations by default. It specifies the `serializer_class` and the `queryset` 

Once that was done, the next thing is to update our `urlpatterns` list so that we can actually go to those routes in our browser

```python
#backend/urls.py
from django.contrib import admin
from django.urls import path, include
from rest_framework import routers
from todo import views

router = routers.DefaultRouter()
router.register(r'todos', views.TodoView, 'todo')

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include(router.urls))
]
```

This was the finally step in building out our API. We can now perform CRUD operations on the `Todo` model. The router class allows us to make the following queries:

- `/todos/` return a list of all the `Todo` objects. `Create` and `READ` operations can be done here
- `/todos/id` returns a single `Todo` object using the `id` primary key or `pk` as I’ve seen it in shorthand. `UPDATE` and `DELETE` can be performed here.

The Django REST Framework really does a lot of heavy lifting here I’m really surprised, though I’m not super sure of HOW all of this happens. Very glad I went through the exhaustive tutorial first cause otherwise I’d be super lost here.