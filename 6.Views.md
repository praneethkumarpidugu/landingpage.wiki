Now from the previous section we are going to add our forms to the views.py
Lets render a data to home.html from views.py with context dictionary variables. we will give a validation as an example to display sample text with authentication validation using request.

```python
......
def home(request):
 title = 'You are not logged in'
 if request.user.is_authenticated():
  title = 'My Title %s' %(request.user)
 context = {
  "template_text": title
 }
 
 return render(request, "home.html", context)
```

Lets add the context dictionary in home.html

```html
<!DOCTYPE html>
<html>
<head lang="en">
    <meta charset="UTF-8">
    <title></title>
</head>
<body>
<h1>{{ template_title }}</h1>
</body>
</html>
```