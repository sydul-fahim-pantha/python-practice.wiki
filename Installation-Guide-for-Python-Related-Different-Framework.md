
# Django Setup Guide for Beginner

* This is recommended that you read the whole documentation for a better understanding 
* Otherwise you can just jump to the section [All the Commands in a nutshell](#all-the-commands-in-a-nutshell-for-desperate-developer)

## Install pip 
* The easiest is to use the standalone pip installer.
* If your distribution already has pip installed, you might need to update it if it’s outdated. 
* If it’s outdated, you’ll know because installation won’t work.  
`$ sudo apt-get install python3-pip`

## Setup virtualenv 
* Take a look at [virtualenv](https://docs.djangoproject.com/en/2.1/intro/contributing/#getting-a-copy-of-django-s-development-version) 
* This tool provide isolated Python environments, which are more practical than installing packages systemwide. 
* It’s a good idea to keep all your virtualenvs in one place, for example in .virtualenvs/ in your home directory. 
* Create the directory  
`$ mkdir ~/.virtualenvs`
* Install virtual environment  
`$ pip3 install virtualenv`
* Setup Django version specific virtual environment directory    
`$ virtualenv ~/.virtualenvs/django-version`
* Activate the specific virtual environment   
`$ source ~/.virtualenvs/django-version/bin/activate`
* Install required version of Django within the activated virtual environment   
`$ pip3 install Django==Django-version`
* Verifying the installation  
`>>> import django`  
`>>> print()django.get_version()` 

## All the Commands in a Nutshell (For Desperate Developer)
`$ sudo apt-get install python3-pip`  
`$ mkdir ~/.virtualenvs`    
`$ pip3 install virtualenv`    
`$ virtualenv ~/.virtualenvs/django-version`  
`$ source ~/.virtualenvs/django-version/bin/activate`  
`$ pip3 install Django==Django-version`  
`$ python3`    
`>>> import django`    
`>>> print()django.get_version()`   
