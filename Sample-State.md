```javascript

{
  entities: {
    workspaces: {
      1: {
        id: 1,
        name: "Engineering",
        description: "Backend team"

      },
      2: {
        id: 2,
        name: "Marketing",
        description: "Marketing team"
      },
    },
    users: {
      1: {
        id: 1,
        name: "Paul Cho",
        email: "pcho@asauna.com"
      },
      2: {
        id: 2,
        name: "Julie Suh",
        email: "jsuh@asauna.com"
      },
      3: {
        id: 3,
        name: "Eric Suh",
        email: "esuh@asauna.com"      
      },
    },
    workspaceUsers: {
      1: {
        id: 1,
        user_id: 1,
        workspace_id: 1
      },
      2: {
        id: 2,
        user_id: 2,
        workspace_id: 2
      },
      3: {
        id: 3,
        user_id: 3,
        workspace_id: 2    
      },
    },
    projects: {
      1: {
        id: 1,
        name: "Cool Feature"
      },
      2: {
        id: 2,
        name: "Another Cool Feature"
      },
      3: {
        id: 3,
        name: "Marketing Strategy"
      },
    }
    tasks: {
      1: {
        id: 1,
        name: "Add Button",
        description: "Create a button for form",
        due_date: "June 25",
        userId: 1
      },
      2: {
        id: 2,
        name: "Make Ad",
        description: "Post an Ad",
        due_date: "May 29",
        userId: 2
      },
      3: {
        id: 3,
        name: "Purchase flyers",
        description: "500 flyers",
        due_date: "June 2",
        userId: 2
      },
      4: {
        id: 4,
        name: "Convention",
        description: "Network with potential customers",
        due_date: "June 4",
        userId: 3
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signupForm: ["Name/email cannot be blank"],
    workspaceForm: ["Workspace name cannot be blank"],
    projectForm: ["Project name cannot be blank"]
  },
  session: { currentUserId: 2 }
}