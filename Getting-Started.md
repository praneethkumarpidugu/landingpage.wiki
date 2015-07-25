For the novice users, we are going to create the whole project in the virtualenvironment which acts like a seperate dist library where we are going to install all dependency packages. To my understanding, even if we screw up or break any packages it doesn't effect the main system libraries.

```shell
$pip install virtualenv
```

create a folder for instance "landing page" and activate the virtual environment:

```shell
$mkdir landingpage
$cd landingpage
$virtualenv .
$source bin/activate
```

Now we are going to create django==1.8 and create our project

```shell
$pip install django==1.8
$django-admin.py startproject mvp
```
If you are curious to just test out the project, start the development server as :

```shell
$cd mvp
$python manage.py runserver
```
if you copy the development server and paste it in your browser you will notice the first default page.