**HTML**
* `GET /` `StaticPagesController#root`



**API Endpoints**

users
* `GET /api/users` - returns the user information of project and task assignments for the User Search feature
* `POST /api/users` - sign up

session

* `POST /api/session` - log in
* `DELETE /api/session` - log out

projects

* `GET /api/projects` - returns relevant project (filtered by data/params)
* `GET /api/project/:id` - returns project
* `POST /api/project` - creates a project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - remove a project

tasks

* `GET /api/tasks` - returns relevant tasks (filtered by data/params)
* `GET /api/task/:id` - returns task
* `POST /api/task` - creates a task
* `PATCH /api/tasks/:id` - edit a task
* `DELETE /api/tasks/:id` - remove a task

sections

* `GET /api/:projectId/sections` - returns sections for project
* `DELETE /api/:projectId/sections/:sectionId` - removes a section 
* `POST /api/:projectId/sections/` - creates section for project
* `PATCH /api/:projectId/sections/:sectionId` - edits section for project

teams

* `GET /api/teams` - returns relevant teams (filtered by data/params)
* `GET /api/team/:id` - returns team
* `POST /api/team` - creates a team
* `PATCH /api/team/:id` - edit a team
* `DELETE /api/team/:id` - remove a team

team members

* `GET /api/:teamId/teammembers` - returns team members
* `GET /api/:teamId/teammembers/:teamMemberId` - returns a team member
* `POST /api/:teamId/teammembers` - adds a team member 
* `DELETE /api/:teamId/teammembers/:teamMembersId` - remove a team member


