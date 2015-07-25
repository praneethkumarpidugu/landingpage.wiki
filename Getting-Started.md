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
