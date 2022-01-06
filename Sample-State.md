```JS
{
   entities: {

     users: {
       1: {
         id: 1,
         name: "Randy Marsh",
         email: "rmarsh@sp.com"
       },
       2: {
         id: 2,
         name: "Frank Reynolds",
         email: "warthog@wolfcola.com"
       },
       3: {
         id: 3,
         name: "John Doe",
         email: "mrdoe@aol.com"
       }

     },

   expenses: {
     1: {
       id: 1,
       description: "Breakfast",
       amount: 30.00,
       split_option: "equally",
       payer_id: 3,
       date: 02/05/2021
     },
     2: {
       id: 2,
       description: "Movies",
       amount: 60.00,
       split_option: "equally",
       payer_id: 3,
       date: 02/05/2021
     }
   },

   expense_users: {
     1: {
       id: 1,
       expense_id: 1,
       user_id: 2,
       balance: -15.00
     },
     2: {
       id: 2,
       expense_id: 1,
       user_id: 3,
       balance: 15.00
     },
     3: {
       id: 3,
       expense_id: 2,
       user_id: 3,
       balance: 40.00
     },
     4: {
       id: 4,
       expense_id: 2,
       user_id: 2,
       balance: -20.00
     },
     5: {
       id: 5,
       expense_id: 2,
       user_id: 1,
       balance: -20.00
     }
   },

   groups: {
     1: {
       id: 1,
       name: "Homies",
       type: "Other"
     }, 
     2: {
       id: 2,
       name: "Family",
       type: "Home"
     }
   },

   group_users: {
     1: {
       id: 1,
       group_id: 1,
       user_id: 1
     }, 
     2: {
       id: 2,
       group_id: 1,
       user_id: 2
     },
     3: {
       id: 3,
       group_id: 2,
       user_id: 1
     }, 
     4: {
       id: 4,
       group_id: 2,
       user_id: 3
     }, 
   },

   friendships: {
     1: {
       id: 1,
       user_id: 2,
       friend_id: 3
     }, 
     2: {
       id: 2,
       user_id: 1,
       friend_id: 2
     }
   },

   ui: {
        loading: false,
        modal: "signup" // false if no modal is open
    },
    session: {
        currentUserId: 2
    },
    errors: {
        login: ["Wrong Credentials! You don't belong here!"],
    }

}


```