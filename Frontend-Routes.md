Frontend Routes
Our components are organized as follows:

* Root
   * `Login`
      * (login/signup component goes here)
   * `App`
      * `NavBar`
      * (main component goes here)
      * `Header`

The following routes, defined in `Login`, will render the following components:

* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`

The following routes, defined in `App`, will render components between `NavBar` and `Header`:

* `/home`
   * `TasksDueSoon`
   * `RecentProjects`

* `/tasks`
   * `/:taskId`
      * `TaskForm`
   * `/new`
      * `TaskForm`
   * `TasksDueToday`
   * `TasksToday`
   * `TasksUpcoming`

* `/users/:userId`
   * `/new`
      * `TaskForm`
   * `ProfileComponent`
   * `TasksDueToday`
   * `TasksUpcoming`

* `/projects`
   * `TaskForm`
   * `TasksIndex`
   * `SectionForm`
   * `SectionsIndex`

* `/teams`
   * `ProjectsIndex`
   * `MembersIndex`
   * `DescriptionShow`
   * `DescriptionForm`