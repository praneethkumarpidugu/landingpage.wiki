Now we are going to create a basic view in views.py:

```python
from django.shortcuts import render

def home(request):
 return render(request, "home.html", {})
```
