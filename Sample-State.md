##Sample State
##Sample State

```js
{
  entities: {
    tasks: {
      1: {
        id: 1,
        creatorId: 1,
        project: 1, 
        name: "Sneak around",
        assigneeId: 1,
        due_date: "2019-04-23T18:25:43.511Z";
        description: "secret!!!",
        done: false
      },
      2: {
        id: 2,
        creatorId: 1,
        project: 1, 
        name: "Buy snacks",
        assigneeId: 2,
        due_date: "2019-04-23T18:25:43.511Z";
        description: "need ASAP",
        done: false
      }
    },

    projects: {
      1: {
        id: 1,
        teamID: 1
        name: 'Secret Project',
        description: "It's a secret"
      },
      2: {
        id: 2,
        teamID: 1
        name: 'Not-Secret Project',
        description: "It's not a secret"
      }
    },

    teams: {
      1: {
        id: 1,
        name: "Team Awesome",
        description: "An awesome team"
      }
    },

    users: {
      1: {
        id: 1,
        fname: "Jo",
        lname: "Dee",
        email: "jdee@example.com"
      },
      2: {
        id: 2,
        fname: "Kay",
        lname: "See",
        email: "ksee@example.com"
      },

    },

    teamMemberships: {
      1: {
        id: 1,
        userId: 1
        teamId: 1
      },
      2: {
        id: 1,
        userId: 1
        teamId: 2
      }
    }
  },
  
  session: {
    id: 1
  },

  errors: {
    session: []
  }
}
```