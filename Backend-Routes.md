## HTML
* GET / StaticPagesController#root

## users
* GET /api/users/:id - show a user - returns the user information and all of their notes, notbooks, tags, and reminders.
* POST /api/users - sign up

## session
* POST /api/session - log in
* DELETE /api/session - log out

## notes
* GET /api/notes - index of all notes
* GET /api/notes/:id - show a single note
* POST /api/notes - create a single note
* PATCH /api/notes/:id - update a note
* DELETE /api/notes/:id - destroy a note

## notebooks
* GET /api/notebooks - index of all notebooks
* GET /api/notebooks/:id - show a single notebook
* POST /api/notebooks - create a new notebook
* PATCH /api/notebooks/:id - update a notebook
* DELETE /api/notebooks/:id - destroy a notebook

## tags
* GET /api/tags - index of all tags
* GET /api/tags/:id - show a single tag
* POST /api/tags - create a new tag
* PATCH /api/tags/:id - update a tag
* DELETE /api/tags/:id - destroy a tag


## reminders
* GET /api/reminders - index of all reminders
* GET /api/reminders/:id - show a single reminder
* POST /api/reminders - create a new reminder
* PATCH /api/reminders/:id - update a reminder
* DELETE /api/reminders/:id - destroy a reminder