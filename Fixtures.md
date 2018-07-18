Every part of the application should come with two things :
* tests (page to come)
* fixtures

Fixtures are initial data that populate the database before the app is used. That way developers can check if the interface is relevant for instance (which is not easy to do with empty screens).

Fixtures are written in the `/fixtures` folder of each application. To add fixtures, just put a JSON file inside with the data you want to put in the database. For more information : https://docs.djangoproject.com/fr/2.0/howto/initial-data/

**For users fixtures**

So as allow people to easily use every account in dev mode, the password should be the same for everyone.
Let's choose something easy to remember : "password". Since in the fixtures one don't fill the plain password but the hash, I'll give you it know, it's **pbkdf2_sha256$100000$tos6gO0V3tNL$Vd14vNq3N5MwGX6TsvBV0RW+DQzGpy3OGfKqCtL3kls=**