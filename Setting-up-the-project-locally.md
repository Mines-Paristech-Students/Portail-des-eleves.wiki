Welcome to the very first page of the wiki ! Start here for setting up the project and to learn the workflow we try to keep here.

To start running this project you will first need to clone this repository locally

```
git clone https://github.com/Mines-Paristech-Students/Portail-des-eleves.git
```

You then need to set up :
- The database : a Postgres server running locally
- The backend : an up to date python environment (no python 2) with Django 2.0.x, and all necessary `pip` dependencies
- The frontend

## Database : Postgres
> If you're using a Mac and want an easy app for using postgres, you can check out https://postgresapp.com/.
Postgres does not come with an integrated database navigator such as PhpMyAdmin for MySQL. You'll have to install your own database browser such as DataGrip (paid but free for students) or the PyCharm database tools.

First of all install postgres from this link : https://www.postgresql.org/download/.
Once this is done you will want to create a simple database, and create an user for.

> On Windows, you first need to add psql CLI tools to the PATH.
> Navigate to
> ```
> Control Panel
>  All Control Panel Items
>     System
>       Advanced System Settings
>         Environment Variables
>           from the System Variables box select "PATH"
>               Edit...
> ```
> and add `C:\Program Files\PostgreSQL\9.2\bin` and `C:\Program Files\PostgreSQL\9.2\lib` (replace 9.2 with your version).

To do so, go into a postgres terminal using `psql` from the command line and run the following commands.
On Windows, you'll need to type `psql -U postgres -h localhost`. You'll be prompted a password, enter the one you entered during Postgres installation.

Then, once in the psql invite (there will be a `postgres=#` at the start of each line, or something like that)

```
CREATE USER root WITH PASSWORD 'password';
CREATE DATABASE portail OWNER root;
ALTER USER root WITH SUPERUSER; # Grants all rights to root so as to run tests
```

(Note: maybe it's not necessary to grant super user rights be it works, if anybody finds something less brutal it's great)

And that's it, you're all set. You can exit from the postgres cli using `\q`

> If you have trouble with migrations and you want to reset completely, you can remove the database with `DROP DATABASE portail` and re-do the steps above.

## Backend
### An up to date python environment
Make sure to have a fairly up to date version of python (3.6 or newer) and make sure this is what is called when running `python` from the command line (you can use `python --version`).

We'll use Pipenv for dependencies management (more details in [[Environment and dependencies]]). Install it and install the project dependencies specified in the Pipfile
```
pip install pipenv
cd PATH/TO/PROJECT/Portail-des-eleves/
pipenv install
```

You may now activate the Pipenv shell by running
```
pipenv shell
```

Finally install the project dependencies `pip install -r requirements.txt`

Inside this virtualenv, you should now be able to get the backend running with 
```python manage.py runserver```

### Lastest Django settings
The last command probably showed warnings about migrations to apply. You need to apply them : `python manage.py migrate`

## Frontend : Angular set-up
On the frontend side, you need to install all the required dependencies (specified in`package.json`).

```
cd frontend/
npm install
```

You can then run the app with `ng serve`

## In the end

You should be able to access the Django API through `localhost:8000` (useful to test the API) and the angular server though `localhost:4200`

## Fixing errors
If you chose another database, user or password for postgres you will need to update your `backend/settings.py` file accordingly. Also check the port number on which postgres is running.