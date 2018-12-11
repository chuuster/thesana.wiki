# Frontend Routes 

Our components are organized as follows: 
* `Root` 
  * `App` 
    * `NavBar`
    * `SideBar` 
    * Main Component 

The following routes, defined in `App`, will render components like so: 
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

* `/`
  * `TaskDueIndex`
    * `TaskDueIndexItem`
  * `ProjectIndex`
    * `ProjectIndexItem`

* `/projects/:id`
  * `TaskIndex`
    * `TaskIndexItem`

* `/projects/:id/tasks/:id`
  * `TaskShow`

* `/teams/:id`
  * `TeamShow`

