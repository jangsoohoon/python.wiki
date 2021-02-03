### use generic view 
blog - views.py
```
from django.views.generic import ListView, DetailView

class PostListView(ListView):
  model = Post
  template_name = 'blog/home.html' #<app>/<model>_<viewtype>.html in this case app: blog , model :Post, viewtype: list
  context_object_name = 'posts' # to match the variable name between html and model
  ordering = ['-date_posted'] # - is desc 

class PostDetailListView(DetailView):
  model = Post

```

blog - url.py
```
from .views import PostListView, PostDetailListView
path('post/<int:pk>/', PostDetailListView.as_view(), name='post-detail'),
```

***
post/<int:pk>/ is for rest API So the detail request url is going to be post/1 
***

blog - home.html
```
<h2><a class="article-title" href="{% url 'post-detail' post.id %}">{{ post.title }}</a></h2>
```

***
{% url 'post-detail' post.id %} ==> post-detail is from path name in url.py and post.id is to set the id for rest api
***
