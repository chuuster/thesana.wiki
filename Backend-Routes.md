# Backend Routes 

## HTML 

* `GET / StaticPagesController#root` 

## API Endpoints 
### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `projects`
* `GET /api/projects` - returns projects that a user is part of 
* `GET /api/projects/:id` - returns project info 
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - edits project info 
* `DELETE /api/projects/:id` - delete project 

* `GET /api/projects/:id/tasks` - returns all tasks belonging to a project
* `POST /api/projects/:id/tasks` - creates a task within a project 

### `tasks`
* `GET /api/tasks/:id` - returns task info 
* `PATCH /api/tasks/:id` - edits task info 
* `DELETE /api/tasks/:id` - delete task 

### `teams`
* `GET /api/teams` - returns all teams that a user is part of 
* `GET /api/teams/:id` - returns team information 
* `POST /api/teams` - creates a team
* `PATCH /api/teams/:id` - edits team info 
* `DELETE /api/teams/:id` - delete team
