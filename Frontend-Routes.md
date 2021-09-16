User-Facing Routes
***

# <code>/</code>
***
This page will display either the homepage of lists or redirects to login page if the user is not signed in. 
* GET /

# <code>/app/list/:id</code>
***
This page displays a list which a logged in user can use to create new lists, create new tasks, and to search through both tasks and links.
* GET  /list/:id
* POST /list/:id
* DELETE /list/:id


# <code>/app/inbox/:date</code>
***
This page will generate a list of tasks based off of due dates and insert them into your inbox.
* GET  /app/inbox/:date

# <code>/login</code>
***
This page displays a log in form
* GET /login
* POST/login




# <code>/sign-up</code>
***
This page displays a signup form.
* GET /signup
* POST /signup



# <code>/tasks/</code>
***
This page displays individual task information.
* POST /tasks
* GET /tasks/:id
* PUT /tasks/:id
* DELETE /tasks/:id



# <code>/search</code>
***
These routes are for the search function
* POST /search
* GET /search/:query


