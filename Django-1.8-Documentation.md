# Tutorial
**Creating a project**  

    $ django-admin startproject NAME_PROJECT  

This will create a mysite directory in your current directory.

=

**Database setup**  

    $ python manage.py migrate  

The migrate command looks at the INSTALLED_APPS setting and creates any necessary database tables according to the database settings in your mysite/settings.py file and the database migrations shipped with the app (we’ll cover those later).  

=

**The development server**  

To run the server on your computer (port: 127.0.0.1:8000):  

    $ python manage.py runserver  

instead you can run the server on the local home network as such:  

    $ sudo python manage.py runserver 192.168.1.#n:80  

=

**Create an app**  

    $ python manage.py startapp NAME_APP  

Then edit the mysite/settings.py file, and change the INSTALLED_APPS setting to include the string 'polls'. So it’ll look like this:

**mysite/settings.py**  

    INSTALLED_APPS = (  
      'django.contrib.admin',  
      'django.contrib.auth',  
      'django.contrib.contenttypes',  
      'django.contrib.sessions',  
      'django.contrib.messages',  
      'django.contrib.staticfiles',  
      'NAME_APP',  
    )

=

**Useful Links**

[Template Tags and Filters](https://docs.djangoproject.com/en/1.8/ref/templates/builtins/#built-in-filter-reference)

[Models Query Sets](https://docs.djangoproject.com/en/1.8/ref/models/querysets/)

[Model Fields](https://docs.djangoproject.com/en/1.8/ref/models/fields/)

=

**To find more information, visit** 

[Django 1.8 Documentation](https://docs.djangoproject.com/en/1.8/)
https://docs.djangoproject.com/en/1.6/ref/models/querysets/