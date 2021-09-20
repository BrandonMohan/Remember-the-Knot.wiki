API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Lists
A logged in user may edit, submit, and delete lists
* <code>PUT/lists/:id</code>
* <code>POST /lists/:id</code>
* <code>DELETE /lists/:id</code>

## Tasks
A logged in user may edit, submit, and delete tasks
* <code>PUT/tasks/:id/</code>
* <code>POST /tasks/:id/</code>
* <code>DELETE /tasks/:id/</code>

## Searches
A logged in user may submit a search requests on tasks 
* <code>POST/searches/</code>