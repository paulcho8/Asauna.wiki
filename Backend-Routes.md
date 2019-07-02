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
* `GET /api/workspaces/:workspace_id/projects/` - returns relevant projects
* `GET /api/projects/:id` - returns project
* `POST /api/workspaces/:workspace_id/projects` - create a new project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - delete a project

## `tasks`
* `GET /api/workspaces/:workspace_id/tasks/` - returns relevant tasks
* `GET /api/tasks/:id` - returns task
* `POST /api/workspaces/:workspace_id/tasks` - create a new task
* `PATCH /api/tasks/:id` - edit a task
* `DELETE /api/tasks` - delete a task