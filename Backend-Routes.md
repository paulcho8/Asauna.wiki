# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
## `users`
* `GET /api/users` - home page or user profile page that contains tasks and projects
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `workspaces`
* `GET /api/workspaces/:id` - returns workspace
* `POST /api/workspaces` - create a new workspace
* `PATCH /api/workspaces/:id` - edit a workspace

## `projects`
* `GET /api/workspaces/:workspace_id/projects/:id` - returns project
* `POST /api/workspaces/:workspace_id/projects` - create a new project
* `PATCH /api/workspaces/:workspace_id/projects/:id` - edit a project
* `DELETE /api/workspaces/:workspace_id/projects` - delete a project

## `tasks`
* `GET /api/tasks/:id` - returns task
* `POST /api/tasks` - create a new task
* `PATCH /api/tasks/:id` - edit a task
* `DELETE /api/tasks` - delete a task