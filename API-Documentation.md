API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Lists
**A logged in user may edit, submit, and delete lists
* PUT/lists/:id
* POST /lists/:id
* DELETE /lists/:id

## Tasks
A logged in user may edit, submit, and delete tasks
* PUT/tasks/:id
* POST /tasks/:id
* DELETE /tasks/:id

## Searches
A logged in user may submit a search requests on tasks 
* POST/searches/