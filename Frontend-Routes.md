Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)


The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
  * `TaskIndex(filtered for user)`
  * `ProjectIndex(filtered for user)`
* `/task/new`
  * `TaskCreate`
* `/task/:taskId`
  * `TaskShow`
* `/tasks/:taskId/edit`
  * `TaskEdit`
* `/team/:teamId`
  * `TeamShow`
  * `TeamMemberIndex`
* `/team/new`
  * `TeamCreate`
* `/project/new`
  * `ProjectCreate`
* `/projects/:projectId/edit`
  * `ProjectEdit`
* `/project/:projectId/list`
  * `ProjectShow`
  * `TaskIndex(filtered by project)`
* `/project/:projectId/board`
  * `ProjectShow`
  * `TaskIndex(filtered by project)`

