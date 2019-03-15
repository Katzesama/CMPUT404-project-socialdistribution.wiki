###  In order to run our application, please at least install the following: 

**Virtual environment:** 

`virtualenv venv --python=python3`

`source venv/bin/activate`

**Get into project folder:**

`cd freerider`

**Django:** 

`pip install Django==2.1.5 `

**Requirement.txt**

`pip install requirements.txt `

**Create the tables in database:**

`python manage.py migrate  --run-syncdb`

**Create a user to log into the admin site:**

`python manage.py createsuperuser`

**Run the Django project:**

`python manage.py runserver`


now you can try our application !