## `HTML`
* `GET / StaticPagesController#root`

## `users`
* `GET /api/users` - show a user - returns the user information and all of their note title/id and notebooks
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `notes`
* `GET /api/notes/:id` - return a single note of the current user's
* `POST /api/notes` - create a single note
* `PATCH /api/notes/:id` - update a note
* `DELETE /api/notes/:id` - destroy a note

## `notebooks`
* `POST /api/notebooks` - create a new notebook
* `PATCH /api/notebooks/:id` - update a notebook
* `DELETE /api/notebooks/:id` - destroy a notebook

## `tags`
* `GET /api/tags/` - return current user's tag data
* `POST /api/tags` - create a new tag
* `PATCH /api/tags/:id` - update a tag
* `DELETE /api/tags/:id` - destroy a tag

Note: Index routes for notes, notebooks and tags are unnecessary as this will be rendered in the `api/users/show.json.jbuilder` view.