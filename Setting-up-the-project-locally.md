*If you are a beginner, you might want to read [[this page|For beginners]] first.*

Here, you will learn how to set up the project and how to learn the workflow we try to keep here. First, clone this repository locally:

```
git clone https://github.com/Mines-Paristech-Students/Portail-des-eleves.git
```

You then need to set up:
- The database: a Postgres server running locally.
- The backend: an up to date python environment with Django 2.0.x, and all necessary `pip` dependencies.
- The frontend.

## Database: Postgres
> If you're using a Mac and want an easy app for using Postgres, you can check out https://postgresapp.com/.

Postgres does not come with an integrated database navigator such as PhpMyAdmin for MySQL. You'll have to install your own database browser such as DataGrip (paid but free for students) or the PyCharm database tools.

First of all install Postgres from this link : https://www.postgresql.org/download/. Then, create a simple database and an user for it.

> On Windows, you first need to add the psql CLI tool to the PATH.  
> Type `path` into the Start Menu (press the `Windows` button and type `path`), and click on `Edit the system environment variables`.  
> Click on `Environment Variables`.  
> From the `System Variables` box select `PATH`, `Edit`, and add `C:\Program Files\PostgreSQL\9.2\bin` and `C:\Program Files\PostgreSQL\9.2\lib` (replace 9.2 with your version).

To do so, go to a Postgres terminal using `psql` from the command line and run the following commands.
On Windows, you'll need to type `psql -U postgres -h localhost`. You'll be prompted a password, enter the one you entered during Postgres installation.

Then, once in the psql invite (there will be a `postgres=#` at the start of each line, or something like that):

```
CREATE USER root WITH PASSWORD 'password';
CREATE DATABASE portail OWNER root;
ALTER USER root WITH SUPERUSER; # Grants all rights to root so as to run tests
```

(Note: maybe it's not necessary to grant super user rights, if anybody finds something less brutal it's great).

And that's it, you're all set. You can exit from the Postgres CLI using `\q`.

> If you want to reset the database completely (for instance after failed migrations), use `DROP DATABASE portail;` and `CREATE DATABASE portail OWNER root;`.

## Backend

### An up to date python environment
Download and install the most recent version of Python from https://www.python.org (3.7 or newer). In Windows, agree when the Python installer asks you to add Python to the PATH. After installation, if you type `python` from the command line, this should run the version you have just installed.

We'll use venv to create a virtual environment. Set it up:

```
cd path/to/project/Portail-des-eleves/backend
python -m venv venv
```

Then, activate the virtual environment: use `source venv/bin/activate` on Mac or Linux, `venv\Scripts\activate.bat` on Windows. There should be a `(venv)` at the beginning of each line in your command prompt.

Finally, install the dependencies with `pip install -r requirements.txt`.`

### Copy the `.env` file
Go to `path/to/project/Portail-des-eleves/backend/backend`. There should be a `.env.dist` file. Copy it in the same folder with the name `.env`.

### Run Django

Inside the virtual environment, you should now be able to get the backend running with `python manage.py runserver`.

The last command probably showed warnings about migrations to apply. Run `python manage.py migrate`.

## Frontend: React
On the frontend side, you need to install all the required dependencies (specified in `package.json`).

```bash
cd path/to/project/Portail-des-eleves/frontend
npm install
```

You can then run the app with `npm run start`

## In the end

You should be able to access the Django API through `localhost:8000` (useful to test the API) and the React server through `localhost:4200`

## Fix errors
If you chose another database, user or password for Postgres, you will need to update your `backend/backend/.env` file accordingly. Also check the port number on which your database is running.