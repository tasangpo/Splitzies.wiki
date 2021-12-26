## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - Sign Up (Creates a new user)
* `GET /api/users:id` - User's show page (shows expenses, balance and option to create a new expense with this user)

### `session`
* `POST /api/session` - Log in user
* `DELETE /api/session` - Log out user

### `expenses`
* `GET /api/expenses` - shows all expenses for logged in user
* `GET /api/expenses/:id` - show page for a particular expense (show all details: all users associated with that expense and what each person owes)
* `POST /api/expenses` - creates a new expense
* `PATCH /api/expenses/:id` - allows for user to edit the bill (form should be same as creating with prefilled info)
* `DELETE /api/expenses/:id` - deletes the expense entirely for all users associated with it

### `groups`
* `GET /api/groups` - shows all groups logged in user is associated with
* `GET /api/groups/:id` - show page for a particular group (show all details: expenses for that group and all users associated with that group)
* `POST /api/groups` - creates a new group
* `PATCH /api/groups/:id` - allows for user to edit the group (form should be same as creating with prefilled info)
* `DELETE /api/groups/:id` - deletes the group entirely for all users associated with it

### `friends`
* `GET /api/friends` - shows all friends
* `GET /api/friends/:id` - displays a friend
* `POST /api/friends` - add a friend
* `DELETE /api/friends/:id` - remove a friend


