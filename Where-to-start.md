If you're new to web development, it may be useful to spend some time learning basics before diving right into this project ! There may be a lot a new concepts here, so don't panic if you feel overwhelmed, just go step by step 😉

## Overall structure

Here is what you need to know about the overall frameworks, libraries, and technologies used. Feel free to browse around and have a look at the tutorials proposed, to get a good understanding of the project !

* The **backend** is powered by [Django](https://www.djangoproject.com/). It's a Python web framework that can be used on its own, but we'll only use it as a backend : it will handle all requests to the database thanks to the models you define.

* The **frontend** is powered by [Angular](https://angular.io/). It's a framework written in TypeScript (JavaScript with additions) and enables to build highly dynamic websites (allowing for example to update some parts of the web page without reloading it entirely). We'll use it to render the web pages with the data provided by the Django backend.

* The link between the backend and the frontend is made by a **REST API**, thanks to [Django REST framework](https://www.django-rest-framework.org/). The backend will receive HTML requests (get/post/put/delete) and return a formatted file with all the required information. For example, for a user profile request it will return the user's name, email adress, profile picture url, etc. This information is then used by the frontend to render the web page.

You'll find more information and tutorials on the official websites, and Mozilla also has a good tutorial for Django : https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django.

## Other useful tools
If you don't know what **git** is, you might want to have a look [here](https://guides.github.com/introduction/git-handbook/) for an introduction, [here](https://linuxacademy.com/blog/linux/git-terms-explained/) for an explanation of the terms, and [here](http://rogerdudler.github.io/git-guide/index.fr.html) for a recap of important commands. And mind the distinction with GitHub !

If you don't know what IDE to use, PyCharm is a good choice (Professional license is free for students and Community Edition is free and open source).

In order to keep the code well formatted, please use [Black](https://github.com/psf/black#installation-and-usage). You can configure it with any IDE to run it on save.