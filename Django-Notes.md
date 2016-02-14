# Views

A [**view**](https://docs.djangoproject.com/en/1.9/topics/http/views/) function, or view for short, is simply a Python function that takes a Web request and returns a Web response. This response can be the HTML contents of a Web page, or a redirect, or a 404 error, or an XML document, or an image . . . or anything, really. The view itself contains whatever arbitrary logic is necessary to return that response. This code can live anywhere you want, as long as it’s on your Python path. There’s no other requirement–no “magic,” so to speak. For the sake of putting the code somewhere, the convention is to put views in a file called views.py, placed in your project or application directory.


# Forms
Unless you’re planning to build websites and applications that do nothing but publish content, and don’t accept input from your visitors, you’re going to need to understand and use [**forms**](https://docs.djangoproject.com/en/1.9/topics/forms/).

Django provides a range of tools and libraries to help you build forms to accept input from site visitors, and then process and respond to the input.

# Models

A [**model**](https://docs.djangoproject.com/en/1.9/topics/db/models/) is the single, definitive source of information about your data. It contains the essential fields and behaviors of the data you’re storing. Generally, each model maps to a single database table.

The basics:

* Each model is a Python class that subclasses `django.db.models.Model`.
* Each attribute of the model represents a database field.
* With all of this, Django gives you an automatically-generated database-access API; see Making [queries](https://docs.djangoproject.com/en/1.9/topics/db/queries/).



