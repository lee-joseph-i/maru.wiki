## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users - returns the user information of displayed Tasks and Projects and (BONUS: for the People/Task/Project Search feature)
* POST /api/users - sign up

### session
* POST /api/session - log in
* DELETE /api/session - log out

### tasks
* GET /api/tasks - returns relevant tasks (filtered by data/params)
* GET /api/tasks/:id - returns task
* POST /api/tasks - creates a task
* PATCH /api/tasks/:id - edit a task
* DELETE /api/tasks/:id - remove a task

### projects
* GET /api/projects - returns relevant tasks (filtered by data/params)
* GET /api/projects/:id - returns task
* POST /api/projects - creates a task
* PATCH /api/projects/:id - edit a task
* DELETE /api/projects/:id - remove a task

### teams
* GET /api/teams - returns relevant tasks (filtered by data/params)
* GET /api/teams/:id - returns a team
* POST /api/teams - creates a team
* PATCH /api/teams/:id - edit a team
* DELETE /api/teams/:id - remove a team