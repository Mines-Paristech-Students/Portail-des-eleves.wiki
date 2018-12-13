## Python environment
Make sure to have a fairly up to date version of python (3.6 or newer) and make sure this is what is called when running `python` from the command line (you can use `python --version`).

[Pipenv](https://docs.pipenv.org/) will help us to set up a virtualenv for this project and install all the dependencies needed. It combines `pip` and `virtualenv` by automatically installing and updating the dependencies specified in a file named `Pipfile` (a replacement of `requirements.txt`).

### Install
You first need to install `pipenv` if you don't already have it
```
pip install pipenv
```

Inside the project directory, install the dependencies already specified in the `Pipfile`
```
cd PATH/TO/PROJECT/Portail-des-eleves/
pipenv install
```

### Utilisation

You may now activate the Pipenv shell by running
```
pipenv shell
```

Inside this virtualenv, you should now be able to get the backend running with `python manage.py runserver`. You can also specify PyCharm to use this pipenv environment as the project interpreter.

### Missing dependencies 
Missing dependencies can be installed using `pipenv install <package>`, which basically updates the `Pipfile` and runs `pip` to install the package.


## npm
On the frontend side, all the required dependencies (specified in `package.json`) can be installed with npm.

```
cd frontend/
npm install
```

You can then run the app with `ng serve`.

_TODO : how to upgrade packages and/or update `package.json` if more dependencies are needed ?_