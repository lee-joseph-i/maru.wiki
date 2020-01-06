```js
{
   entities: {
     tasks: {
       1: {
         id: 1,
         title: "Create first draft of Supersana schema",
        body: "As a first step towards your FS project, setup a draft of your schema (expect it to evolve as you work on 
                your project)",
         assigneeId: 1,
         creatorId: 1,
         complete: False
         dueDate: 2019-12-31
       },
       2: {
         id: 2,
         title: "Create sample state",
         body: "Create an outline of what your app's store will look like. This should be like a store snapshot, with each 
                slice populated with some dummy data.",
         assigneeId: 1,
         creatorId: 1,
         complete: False
         dueDate: 2020-1-2
       },
       3: {
         id: 3,
         title: "Create frontend and backend routes",
         body: "Create a rough-draft of your frontend and backend routes.",
         assigneeId: 1,
         creatorId: 1,
         complete: False
         dueDate: 2020-1-3
       },
     },
     users: {
       1: {
         id: 1,
         username: "Joseph Lee",
         profilePic: "** (Look into how image assets are used)** ",
         teams: [1],
         createdTasks: [1, 2, 4],
         createdProjects: [1, 6], 
       }
     },
     projects: {
       1: {
         id: 1,
         name: "Full Stack Project",
         description: "Build your first (but not last) FS project - from scratch!",
         teamId: 1,
         creatorId: 1,
         tasks: [1, 2, 3],
       }
     },
     teams: {
       1: {
         id: 1,
         teamName: "Joe Solo",
         description: "Ain't nobody praying for me",
       }
     },
   },
   ui: {
     loading: true/false
   },
   errors: {
     login: ["Incorrect username/password combination"],
     titleForm: ["Title cannot be blank"],
   },
   session: { currentUserId: 1 }
}
```
