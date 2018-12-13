# Frontend Routes 

Our components are organized as follows: 
* `Root` 
  * `App` 
    * `NavBar`
    * `SideBar` 
    * `Home`

The following routes, defined in `App`, will render components like so: 
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

* `/home`
  * `SideBarContainer`
  * `MainContent`
    * `TaskDueIndex`
      * `TaskDueIndexItem`
    * `ProjectIndex`
      * `ProjectIndexItem`

* `/projects/:id`
  * `SideBarContainer`
  * `MainContent`
    * `TaskIndex`
      * `TaskIndexItem`

* `/projects/:id/tasks/:id`
  * `SideBarContainer`
  * `MainContent`
    * `TaskIndex`
      * `TaskIndexItem`
    * `TaskShow`

* `/teams/:id`
  * `SideBarContainer`
  * `MainContent`
    * `TeamShow`

