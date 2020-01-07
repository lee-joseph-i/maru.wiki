Frontend Routes
Our components are organized as follows:

* Root
   * `Landing`
      * `Navbar` (login/signup as well as informational dropdowns goes here)
      * (main component goes here)
   * `App`
      * `NavBar`
      * (main component goes here)
      * `Header`

The following routes, defined in `Landing`, will render the following components under the `NavBar:

* `/`
   * `Splash` (the root/initial page that introduces the app)
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`

The following routes, defined in `App`, will render components between `NavBar` and `Header`:

* `/home`
   * `TasksDueSoon`
   * `RecentProjects`

* `/tasks`
   * `/:taskId` (task show is embedded in tasks index)
      * `TaskForm` (task edit form is embedded in tasks index)
   * `/new` 
      * `TaskForm` (task create form is embedded in tasks index)
   * `TasksDueToday`
   * `TasksUpcoming`

* `/users/:userId`
   * `/new`
      * `TaskForm` (in the user's show page, new tasks can be created for this user)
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