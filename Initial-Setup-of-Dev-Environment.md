Install Python

Install pip

`python3 -m pip install -U pip`

This installs pip in your ~/.local/bin directory
This runs Python's built-in pip module as if it were a command line executable 'pip install -U pip' to install the command line pip.  The -U means to upgrade any dependent packages that the latest version of the package requires.

The above installs pip in your ~/.local/bin directory.  Now that this new directory exists your ~/.profile will add this to PATH the next time you login, so for now just source it manually

`source ~/.profile`

Install Python's virtual environments

`pip install virtualenv`

Create a Python virtual environment

`virtualenv JanusEnv`

Go into the virtual environment

`cd JanusEnv`

`source bin/activate`

Install Django

`pip install django
`
This will be installed in your virtual environment 'janus'

Create a Django project

`django-admin startproject janus`








