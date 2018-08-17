Welcome to the very first page of the wiki!

Start here for setting up the project and to learn the workflow we try to keep here.

## Setting up the project locally

To start running this project you will first need to clone this repository locally:
`git clone https://github.com/Mines-Paristech-Students/Portail-des-eleves.git`

You then need to set up :
- A Postgres server running locally
- An up to date python environment (no python 2) with Django 2.0.x, and all necessary `pip` dependencies

### Postgres
Note : If you're using a Mac and want an easy app for using postgres, you can check out https://postgresapp.com/.
Postgres does not come with an integrated database navigator such as PhpMyAdmin for MySQL. You'll have to install your own database browser such as DataGrip (paid but free for students)

First of all install postgres from this link : https://www.postgresql.org/download/.
Once this is done you will want to create a simple database, and create an user for.

To do so, go into a postgres terminal using `psql` from the command line and run the following commands.

```
CREATE USER root WITH PASSWORD 'password';
CREATE DATABASE portail OWNER root;
ALTER USER root WITH SUPERUSER; # Grants all rights to root so as to run tests

```

(Note: maybe it's not necessary to grant super user rights be it works, if anybody finds something less brutal it's great)

And that's it, you're all set. You can exit from the postgres cli using `\q`

### An up to date python environment
Make sure to have a fairly up to date version of python (3.6 or newer) and make sure this is what is called when running `python` from the command line (you can use `python --version`).

[Pipenv](https://docs.pipenv.org/) will help us to set up a virtualenv for this project and install all the dependencies needed. It combines `pip` and `virtualenv` by automatically installing and updating the dependencies specified in a file named `Pipfile` (a replacement of `requirements.txt`). Missing dependencies can be installed using `pipenv install <package>`, which basically updates the `Pipfile` and runs `pip` to install the package.

You first need to install `pipenv` if you don't already have it
```
pip install pipenv
```

Inside the project directory, install the dependencies already specified in the `Pipfile`
```
cd PATH/TO/PROJECT/Portail-des-eleves/
pipenv install
```

You may now activate the Pipenv shell by running
```
pipenv shell
```

Inside this virtualenv, you should now be able to get the app running with `python manage.py runserver`.

### Last Django settings
The last command probably showed warnings about migrations to apply. You need to apply them : `python manage.py migrate`.

To login to the django admin interface, you need a super user in the database. Use `python manage.py createsuperuser`.

### Angular set-up
On the frontend side, you need to install all the required dependencies (specified in`package.json`).
```
cd frontend/
npm install
```

You can then run the app with `ng serve`.

### Fixing errors
If you chose another database, user or password for postgres you will need to update your `backend/settings.py` file accordingly. Also check the port number on which postgres is running.


## Development workflow

### Creating a new feature
When starting on a new feature for this app, first checkout and pull prod to be up to date.
Then create your feature branch named `YOUR_NAME/FEATURE_NAME`, try to stick to a single `YOUR_NAME` to easily identify which branches belong to whom. Convention will be all snake_case for branch names

As an example I would run

```
git checkout -b florian/my_awesome_feature_number_1
```

You can work on it, do not hesitate to commit frequently. It's best practice in this first step.

### Testing your branch
You've worked on your branche, the app looks good locally and you want to go further in the process. Have you written unit tests ? Have you run tests locally using `python manage.py test` ?

When you're confident with your work, you will want to push your branch.
Before doing so, please (really please do it) rebase your branch on master to squash and rewrite commits correctly.

It's very straightforward, when your branch is checked out, just run
```
git rebase -i master
```

You will be inside a vim editor with the list of all the commits you've made. You can pick, reword, or fix (squash) any commit to make the commit history look nicer. Aggregate commits by topic so that it makes sense, remove all the `Bugfix try number 2` you may have and so on. The idea is that a PR in the end should contain only a few commit and each commit should represent something.

All done ? Your code still work locally ? Then go forward and push your branch.
This will trigger a pipeline in gitlab (if you're not already invited please ping Alexandre or Florian in the slack channel), a few tests will be run to make sure that things will work correctly. Then on the pipeline there will be a button to merge to staging in one-click (not done yet). 

Once the process will be in place, this button will merge your code on the staging branch and will deploy it to a remote server for you to try it in real condition.

### Going to prod

Now you're very confident, what you've worked on is amazing so you create a pull request. This will automatically send a message in slack for someone to review you. Anyone (other than you) can approve the pull request and one approval mean that you can merge your branch to prod.
Yet please wait enough time for anyone else interested in your work to give you feedback. This part means that you can approve someone PR and you need to be cautious when doing so.

Merge your branch to prod, this will also trigger a pipeline on gitlab, if all the tests are successful you will have the ability to deploy the latest version to the production server (not done yet). This will be a one click and you will see directly your changes on the real website.
