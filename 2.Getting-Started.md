For the novice users, we are going to create the whole project in the virtualenvironment which acts like a seperate dist library where we are going to install all dependency packages. To my understanding, even if we screw up or break any packages it doesn't effect the main system libraries.

Open the **terminal**
```shell
pip install virtualenv
```

create a folder for instance "landing page" and activate the virtual environment:

```shell
mkdir landingpage
cd landingpage
virtualenv .
source bin/activate
```

Now we are going to create django==1.8 and create our project

```shell
pip install django==1.8
django-admin.py startproject mvp
```
If you are curious to just test out the project, start the development server as :

```shell
cd mvp
python manage.py runserver
```
if you copy the development server and paste it in your browser you will notice the first default page.
GREAT!!

If you could notice in the previous command, you should have seen a message like you unapplied migrations, your app may not work properly until they are applied. So lets roll-up to migrate and synchronize to the database using following command:

```shell
python manage.py migrate
```
Now we have created the database were we are going to store all our backend stuff. Think it just like a excel sheet or container :dancer: 

If you list out the directory you will notice "db.sqlite3" database. In future if you run into any troubles with the database, you can easily delete it and again perform the migrations.

The very next step we are going to do is to create our superuser also known as user credentials for admin. 

```shell
python manage.py createsuperuser
```
enter username, email(not mandatory), password, password(again)

navigate to django admin server:

```shell
python manage.py runserver
```
GOTO [http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin) and enter admin or superuser "username" and "password"

caution: remember you are not going to use this page for your customers or end-users. you will be using internally within your team to manage backend stuff.

If you would like to checkout the authentication and authorization of admin user check out this page [http://127.0.0.1:8000/admin/auth/user/1/](http://127.0.0.1:8000/admin/auth/user/1/)

Perfect!! Lets create our app, you can name anything you would like in my case I will name it as "formatpage"

```shell
python manage.py startapp formatpage
```
please dont confuse with app and project. Purpose of using django is to create a webapplication or webapp. Here formatpage is the subset of our django project "mvp". :dango: 

Explore the formatpage folder which has these .py files admin.py, models.py, views.py, urls.py