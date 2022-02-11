```JS
{
   entities: {
      expenses: {
         2: {
            id: 2, 
            payer_id: 2, 
            group_id: null, // group is optional, this helps to sort expenses by groups for the groups show page
            description: "Movies", 
            amount: 40, 
            date: "2022-01-31",
            split_option: "equal",
            splitterIds: [1, 2, 4, 3], // these are ID's of users involved with expense. Taking only their ID through jbuilder from associations.
            comments: [ {id: 1, author_id: 1, body: 'Great Movie!'}, {id: 2, author_id: 3, body: 'That was awful' } ]
         }
         3: {
            id: 3, 
            payer_id: 1, 
            group_id: 13, // when group is selected, splitters are populated from the group members
            description: "Dinner", 
            amount: 200, 
            date: "2022-01-31",
            split_option: "equal",
            splitterIds: [1, 2, 4, 3], // expense can be edited to remove or add splitters
            comments: [ {id: 3, author_id: 1, body: 'Yummy yummy'}, {id: 4, author_id: 3, body: 'I loved the wings' } ]
         }
      },
      groups: {
         1: {
            id: 1,
            creator_id: 1,
            name: "Friends",
            group_type: "Home",
            memberIds: [1, 2, 3, 4],
            expenseIds: [37]
         }
      },
      users: {
         1: { 
            id: 1, 
            email: "guest_user@demo.com", 
            name: "Guest User", 
            friendIds: [2,3,4,5,6], 
            expenseIds: [1,2], 
            groupIds: [1] 
         }, 
         2: { 
            id: 2, 
            email: "bob_ross@demo.com", 
            name: "Bob Ross", 
            friendIds: [1,3,4,5,6], 
            expenseIds: [1,2], 
            groupIds: [1] 
         } 
      }
   },

   session: {
      id: 1
   },

   errors: {
      expenses: ["Description can't be blank"],
      friendships: ['User does not exist'],
      groups: ["Group type can't be blank"],
      session: ["Password is incorrect"],
   },

   ui: {
      modal: 'editExpense',
      modalId: 1 // Created this to track the ID since the expense does not actually have a show page on the front end
   },
}


```