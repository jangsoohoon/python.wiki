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

### add template for view
django_project - settings.py
```
INSTALLED_APPS = [
    'blog.apps.BlogConfig', # add app
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```

blog - view.py
```
# dumy data
posts = [
  {
      'author': 'CoreyMS',
      'title': 'Blog Post 1',
      'content': 'First post content',
      'date_posted': 'August 27, 2018'
  },
  {
      'author': 'Jane Doe',
      'title': 'Blog Post 2',
      'content': 'First post content',
      'date_posted': 'August 28, 2018'
  }
]


def home(request):
  context = {
    'posts' : posts
  }
# render which is needed for render to specific template
  return render(request,'blog/home.html', context)

def about(request):
  return render(request,'blog/about.html', {'title':'About'} )
```

blog - templates - blog 
add about.html and home.html and base.html
base.html
```
<!DOCTYPE html>
<html>
<head>
  {% if title %}
  <title>Django Blog - {{ title }}</title>
  {% else %}
  <title>Django Blog</title>
  {% endif %}
</head>
<body>
  {% block content %}{% endblock %} # child block
</body>

</html>
```
home.html
```
{% extends "blog/base.html" %}
{% block content %}  
{% for post in posts%}
    <h1>{{ post.title }}</h1>
    <p>by {{ post.author }} on {{ post.date_posted }}</p>
    <p>{{ post.content }}</p>
  {% endfor %}
{% endblock content %} 
```

about.html
```
{% extends "blog/base.html" %}
{% block content %}  
  <h1>
    about home!
  </h1>
{% endblock content %} 
```

### add bootstrap and css 
create the static folder because dejango use the file for css and js in static folder.
create static - blog - main.css
blog - base.html
```
{% load static %} # to load static folder
```
link usage
dejango can use the name of URL which we set before on url.py
```
urlpatterns = [
    path('home/', views.home, name='blog-home'),
    path('about/', views.about, name='blog-about'),
]
```
blog - templates - blog - base.html
```
<a class="nav-item nav-link" href="{% url 'blog-home' %}">Home</a>
<a class="nav-item nav-link" href="{% url 'blog-about' %}">About</a>
```









