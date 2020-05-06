To develop and test your features locally, you need to set up a local database that will power the website. We'll use a postgresql database for this, as well as django fixtures to populate the database with fake data.

## Postgres install
> If you're using a Mac and want an easy app for using postgres, you can check out https://postgresapp.com/.
Postgres does not come with an integrated database navigator such as PhpMyAdmin for MySQL. You'll have to install your own database browser such as DataGrip (paid but free for students) or the PyCharm database tools.

First of all install postgres from this link : https://www.postgresql.org/download/.
Once this is done you will want to create a simple database, and create an user for.

To do so, go into a postgres terminal using `psql` from the command line and run the following commands
```
CREATE USER root WITH PASSWORD 'password';
CREATE DATABASE portail OWNER root;
ALTER USER root WITH SUPERUSER; # Grants all rights to root so as to run tests
```

> maybe it's not necessary to grant super user rights be it works, if anybody finds something less brutal it's great

And that's it, you're all set. You can exit from the postgres cli using `\q`.

## Django fixtures
Every part of the application should come with two things :
* tests
* fixtures

Fixtures are initial data that populate the database before the app is used. That way developers can check if the interface is relevant for instance (which is not easy to do with empty screens).

Fixtures are written in the `/fixtures` folder of each application. To add fixtures, just put a JSON file inside with the data you want to put in the database. For more information : https://docs.djangoproject.com/fr/2.1/howto/initial-data/

**Users fixtures**

In order to allow people to easily use every account in dev mode, the password should be the same for everyone.
Let's choose something easy to remember : `password`.

In the fixtures (as well as in the database) one doesn't store plain passwords but always the hash, so here it is : 
```
pbkdf2_sha256$100000$tos6gO0V3tNL$Vd14vNq3N5MwGX6TsvBV0RW+DQzGpy3OGfKqCtL3kls=
```

## Reset the database
You may need to populate the initially empty database with the fixtures, or to reset it at some point.

On Unix you can run the script `bash_scripts/create_and_populate_database.bash`

If you prefer to do it manually, the following commands may be useful
* `python manage.py reset_db`
* `python manage.py makemigrations <app>` and `python manage.py migrate`
* `python manage.py loaddata` to put fixtures data into the database