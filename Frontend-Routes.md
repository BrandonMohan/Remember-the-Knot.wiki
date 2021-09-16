User-Facing Routes
***


**/**
***
This page will display either the homepage of lists or a login page if the user is not signed in. 
* GET /



**/app/list/:id**
***
This page displays a list which a logged in user can use to create new lists, create new tasks, and to search through both tasks and links.
* GET  /list/:id
* POST /list/:id
* DELETE /list/:id


**/app/inbox/:date**
***
This page will generate a list of tasks based off of due dates and insert them into your inbox.
* GET  /app/inbox/:date

**/login**
***
This page displays a log in form
* GET /login
* POST/login




**/sign-up**
***
This page displays a signup form.
* GET /signup
* POST /signup



**/tasks/:id**
***
This page displays individual task information on the right half side of the screen when a task is selected.
* GET /tasks/:id
