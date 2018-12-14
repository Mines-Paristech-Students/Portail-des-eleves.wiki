Django automatically manages the database. When someone edits the models, their structure has to be replicated in the DB structure. To do so, one should use the following commands : 
```
python manage.py makemigrations name_of_the_package
python manage.py migrate
```

The first one will create a file in `name_of_the_package/migrations` that contains the code to migrate the DB structure from the previous one to the next one. The second command pushes the changes to the database.
This mechanism is very useful, since it guarantees traceability and ensures that the database can be upgraded to work with the new version of the software.

In theory the migration files [should be shared with everyone via version control](https://docs.djangoproject.com/en/2.1/topics/migrations/#version-control). However, every change in the models create a new file migration file, and between branches, the number of files will explode for nothing. The strategy we will adopt as long as we are in development stage, is to delete every migration file at each change in the database and **to ignore migration files in git**. This should change when shipping the application.

To simplify the process, Unix users can execute `./bash_scripts/create_and_populate_database.bash` to automatically reset the database and populate it with fixtures.