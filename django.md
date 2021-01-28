### version check 
```
python -m django --version
```
### check all of the comment
```
django-admin 
```
### crate new project 

```
django-admin startproject django_project
this project has
__init__.py
settings.py
urls.py
wsgi.py
manage.py
```

### run server
```
python manage.py runserver
```

### create new app 
```
python manage.py startapp blog
```

### make URL pattern 
django_project - urls.py
```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('blog/', include('blog.url')), // set blog URL patter to use URL in blog app by using include
]
```

blog - url.py
```
from django.urls import path
from . import views

urlpatterns = [
    path('home/', views.home, name='blog-home'),
    path('page/', views.page, name='blog-page'),
]
```
blog - views.py
```
from django.shortcuts import render
from django.http import HttpResponse

def home(request):
  return HttpResponse('<h1>Blog Home</h1>')

def page(request):
  return HttpResponse('<h1>Blog page</h1>')
```








