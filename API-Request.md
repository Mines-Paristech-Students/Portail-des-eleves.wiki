# Making requests

The site is build around a frontend and a backend that are distinct (they are respectively managed by Django and React). However, it's obvious they have to communicate in order to make the website work properly. Let's see how one should implement such communication.

# Server side

The most common operations that will be performed will be the CRUD requests (Create, Read, Update, Delete). One should avoid at all cost to reinvent the wheel by using the Django REST framework (http://www.django-rest-framework.org). It provides powerful predefined methods to perform the CRUD operations and thus allows to write less code, that is therefore easier to maintain and less buggy.

# Client side

…