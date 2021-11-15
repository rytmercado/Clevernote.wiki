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
                       user_id: 1,
                       notebook_id: 1,
                    }
                   2: {
                       id: 2,
                       email: "Best CFB team",
                       body: "Georgia Bulldogs",
                       user_id: 2,
                       notebook_id: 2,
                    }
             },
           notebooks: {
                   1: {
                       id: 1,
                       title: "Lists and todos",
                       user_id: 1,
                    },
                   2: {
                       id: 2,
                       email: "Sports",
                       user_id: 2,
                    }
             },
            tags: {
                   1: {
                       id: 1,
                       name: "First Tag",
                       user_id: 1,
                    },
                   2: {
                       id: 2,
                       name: "Second Tag",
                       user_id: 1,
                    }
             },
            noteTags: {
                   1: {
                       id: 1,
                       tag_id: 1,
                       note_id: 1,
                    }
             },
            reminders: {
                   1: {
                       id: 1,
                       reminder_time: 2021-11-15T20:00:00.000Z,
                       user_id: 1,
                       note_id: 1,
                    }
             },
      
         },
       errors: {
            login: ["Incorrect email or password."]
        },
       session: {
           currentUserID: 1
        }
 }