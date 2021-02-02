### migrate
install migrate
```
python manage.py migrate
```
update and apply changes 
```
python manage.py makemigrations
```
create superuser on admin in django
```
python manage.py createsuperuser
```

create model for migrations
blog - models.py
```
from django.db import models
from django.utils import timezone
from django.contrib.auth.models import User

class Post(models.Model):
  title = models.CharField(max_length=100)
  content = models.TextField()
  date_posted = models.DateTimeField(default=timezone.now)
  # IF user deleted then post are deleted as well
  author = models.ForeignKey(User, on_delete=models.CASCADE) 
```
and migration
```
python manage.py makemigrations
```

and check query for generated initial.py
```
python manage.py sqlmigrate blog 0001
```

and apply the change to database
migrate is good to apply the changes because it can apply the changes even though the data are already in.
```
python manage.py migrate
```

the comend can execute the code line by line
```
python manage.py shell
```

```
In [1]: from blog.models import Post

In [2]: from django.contrib.auth.models import User

In [3]: User.objects.all()
Out[3]: <QuerySet [<User: CoreyMS>]>

In [4]: user = User.objects.filter(username='CoreyMS').first()

In [5]: user
Out[5]: <User: CoreyMS>

In [6]: user.id
Out[6]: 1

In [7]: user.pk
Out[7]: 1

In [8]: user = User.objects.get(id=1)

In [9]: user
Out[9]: <User: CoreyMS>

In [4]: Post.objects.all()
Out[4]: <QuerySet []>

In [5]: post_1 = Post(title='Blog 1', content='First Post Content!', author=user 
   ...: )

In [6]: Post.objects.all() this is not show the data we put in because we don't put the data to database
Out[6]: <QuerySet []>

In [7]: post_1.save() we have to do this to save.

In [8]: Post.objects.all()
Out[8]: <QuerySet [<Post: Post object (1)>]>

 Post.objects.all()
Out[3]: <QuerySet [<Post: Blog 1>]>

In [4]: user = User.objects.get(id=1)

In [5]: user
Out[5]: <User: CoreyMS>

In [6]: post_2 = Post(title='Blog 2', content='Secon Post Content!',author_id=us 
   ...: er.id)

In [7]: post_2.save()

In [8]: Post.objects.all()
Out[8]: <QuerySet [<Post: Blog 1>, <Post: Blog 2>]>

In [9]: post = Post.objects.first()

In [10]: post.content
Out[10]: 'First Post Content!'

In [11]: post.date_posted
Out[11]: datetime.datetime(2021, 2, 2, 6, 46, 13, 189664, tzinfo=<UTC>)

In [12]: post.author
Out[12]: <User: CoreyMS>

In [13]: post.author.email
Out[13]: 'CoreyMSchafer@gmail.com'

In [14]: user.post_set
Out[14]: <django.db.models.fields.related_descriptors.create_reverse_many_to_one_manager.<locals>.RelatedManager at 0x16903f7c3c8>

In [15]: user.post_set.all()
Out[15]: <QuerySet [<Post: Blog 1>, <Post: Blog 2>]>

// we can also create the post by using post_set but in this case we don't need to put the user info because django already know the user
In [16]: user.post_set.create(title='Blog 3', content='Third Post Content!')     
Out[16]: <Post: Blog 3>

In [18]: Post.objects.all()
Out[18]: <QuerySet [<Post: Blog 1>, <Post: Blog 2>, <Post: Blog 3>]>
```

put the data form database to view
```
from django.shortcuts import render
from .models import Post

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
    'posts' : Post.objects.all()
  }
  return render(request,'blog/home.html', context)

def about(request):
  return render(request,'blog/about.html', {'title':'About'} )
# Create your views here.
```

change date format 
[https://docs.djangoproject.com/en/2.1/ref/templates/builtins/#date](data format link)
```
<small class="text-muted">{{ post.date_posted | date:"F d, Y" }}</small>
```

