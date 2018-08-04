# Making requests

The site is build around a frontend and a backend that are distinct (they are respectively managed by Django and Angular). However, it's obvious they have to communicate in order to make the website work properly. Let's see how one should implement such communication.

# Server side

The most common operations that will be performed will be the CRUD requests (Create, Read, Update, Delete). One should avoid at all cost to reinvent the wheel by using the Django REST framework (http://www.django-rest-framework.org). It provides powerful predefined methods to perform the CRUD operations and thus allows to write less code, that is therefore easier to maintain and less buggy.

## Managing security with DJF

For now it has not been extensively explored, but it's a most crucial point. Feel free to refer to http://www.django-rest-framework.org/tutorial/4-authentication-and-permissions/ to improve security and to write a little bit of doc here, thank ! 

# Client side

You can make requests to the server with the ApiService defined in angular. To use it, you only have to inject it in the component like this : `constructor(private _apiService: ApiService) { }`

Then you can then request the server use the `get`, `post`, `put` and `delete`methods, that will automatically send the proper headers to authenticate the request.