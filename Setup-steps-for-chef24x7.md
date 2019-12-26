**## Welcome to the chef24x7 wiki!**

For MAC user setup the environment first https://medium.com/@diwassharma/starting-a-python-django-project-on-mac-os-x-c089165cf010

## **Setup MONGO**
`pip install djongo`

Into settings.py file of your project, add:
`
DATABASES = {
'default': {
'ENGINE': 'djongo',
'NAME': 'your-db-name',
}
}
`
`python manage.py migrate`

In case mongo didn't get the directory path try this:

Create path 
`mkdir -p /Users/user/data/db`

`mongod -dbpath=/Users/user/data/db`
