# Code Organization

### Javascripts

One good way to organize your javascript (these days even Rails apps are very JS
heavy) is to have a global Object with the name of your app. This object gets
called the `init()` method on the main application.js file. For example, we can
wrap the init file inside a jquery onready callback so our app knows when to
call all the javascript we've added to the app.

This main init function can be declared in another file, which in turn calls
different functions for different views/features. The code for these
views/features can be nested in an app directory inside the javascript
directory.

It's a bit confusing but it goes like this:

* Our main application.js file calls our APPNAME.init().
* The file where the init() method is defined then calls other functions we'll
  be using in our app.
* Each of these other functions is defined in it's own file nested in
  `javascripts/app/`. That way we can easily browse through different javascript
  features, each one declared in it's own file.

This gives us the ability to change the init function to add/remove any extra
functionality that is defined in it's own separate file - thus keeping our
codebase clean and organized.