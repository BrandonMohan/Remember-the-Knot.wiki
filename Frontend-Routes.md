User-Facing Routes
***

# <code>/</code>
***
This page will display either the homepage of lists or redirects to login page if the user is not signed in. 
* GET /
# <code>/lists/:id</code>
***
This page displays a list which a logged in user can use to create new lists, create new tasks, and to search through both tasks and links.
* GET  /lists/:id
# <code>/login</code>
***
This page displays a log in form
* GET /login
# <code>/sign-up</code>
***
This page displays a signup form.
* GET /signup
# <code>/tasks</code>
***
This page displays individual task information.

* GET /tasks/:id
# <code>/searches</code>
***
These routes are for the search function
* GET /searches/:query


