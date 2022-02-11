## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - Sign Up (Creates a new user)
* `GET /api/users` - Users' index
* `GET /api/users:id` - User's balances (shows expenses, balance and option to create a new expense with this user)

### `session`
* `POST /api/session` - Log in user
* `DELETE /api/session` - Log out user

### `friendships`
* `POST /api/friendships` - add a friend
* `DELETE /api/friendships/:id` - remove a friend

### `expenses`
* `GET /api/expenses` - shows all expenses 
* `GET /api/expenses/:id` - show page for a particular expense (show all details: all users associated with that expense and what each person owes)
* `POST /api/expenses` - creates a new expense
* `PATCH /api/expenses/:id` - allows for user to edit the bill (form should be same as creating with prefilled info)
* `DELETE /api/expenses/:id` - deletes the expense entirely for all users associated with it

### `expense_splits`
* `POST /api/expense_splits` - creates a split for each user involved in the expense
* `DELETE /api/expense_splits/:id` - removes a user from the expense

### `groups`
* `GET /api/groups` - shows all groups 
* `GET /api/groups/:id` - show page for a particular group (show all details: expenses for that group and all users associated with that group)
* `POST /api/groups` - creates a new group
* `PATCH /api/groups/:id` - allows for user to edit the group (form should be same as creating with prefilled info)
* `DELETE /api/groups/:id` - deletes the group entirely for all users associated with it

### `group_members` 
* `POST /api/group_members` - adds a user to the group (groups join table for users)
* `DELETE /api/group_members/:id` - removes a user from a group

### `comments`
* `POST /api/comments` - create a new comment on an expense
* `DELETE /api/comments` - delete the expense comment
