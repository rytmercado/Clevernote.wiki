 ```js
{
     entities: {
           users: {
                   1: {
                       id: 1,
                       email: "rytmercado@gmail.com"
                    }
                   2: {
                       id: 2,
                       email: "other_user@gmail.com"
                    }
             },
           notes: {
                   1: {
                       id: 1,
                       title: "Grocery List",
                       body: "M&M's and popcorn",       
                       tagIds: [3,4,5],
                       userId: 1,
                       notebookId: 1,
                    }
                   2: {
                       id: 2,
                       title: "Best CFB team",
                       body: "Georgia Bulldogs",
                       tagIds: [1,2],
                       userId: 2,
                       notebookId: 2,
                    }
             },
           notebooks: {
                   1: {
                       id: 1,
                       title: "Lists and todos",
                       userId: 1,
                    },
                   2: {
                       id: 2,
                       title: "Sports",
                       userId: 2,
                    }
             },
            tags: {
                   1: {
                       id: 1,
                       name: "First Tag",
                       noteIds: [1,2],
                       userId: 1,
                    },
                   2: {
                       id: 2,
                       name: "Second Tag",
                       noteIds: [1,2],
                       userId: 1,
                    },
             }, 
         },
       errors: {
            login: ["Incorrect email or password."]
        },
       session: {
           currentUserID: 1
        }
 }