# `users`
|column name  	|data type  	|details   	|
|---	|---	|---	|
|`id`  	|integer   	|not null, primary key   	|
|`name`  	|string   	|not null   	|
|`email`  	|string   	|not null, unique   	|
|`password_digest`   	|string   	|not null   	|
|`session_token`   	|string   	|not null, unique   	|
|`created_at`   	|datetime   	|not null  	|
|`updated_at`   	|datetime   	|not null  	|

* index on `name` (when adding users to `groups`, looks for `users` by name)
* index on `session_token`
* index on `email` for login

# `expenses`
|column name   	|data type   	|details   	|
|---	|---	|---	|
|`id`   	|integer   	|not null, primary key   	|
| `description`  	|string   	|not null   	|
|`amount`   	|float   	|not null   	|
|`split_option`   	|string   	|not null   	|
|`payer_id`   	|integer   	|not null   	|
|`date`   	|datetime   	|not null   	|
|`created_at`   	|datetime   	|not null  	|
|`updated_at`   	|datetime   	|not null  	|

* split option is split equally by default (additional options can be by exact amounts, percentage or shares)
* expense will have a user who paid (`payer_id`), there will be a joins table that connects all users that will owe the payer.

# `expense_users`
|column name   	|data type   	|details   	|
|---	|---	|---	|
|`id`   	|integer   	|not null, primary key   	|
| `expense_id`  	|integer   	|not null, foreign key   	|
|`user_id`   	|integer   	|not null, foreign key  	|
|`split_type`   	|string   	|not null 	|
|`balance`   	|integer   	|not null 	|
|`created_at`   	|datetime   	|not null  	|
|`updated_at`   	|datetime   	|not null  	|

* Will connect all users who are associated with an `expense_id`. If the expenses `payer_id` is the `user_id`, that user will be owed the `amount` from the `expenses` table minus his/her split.
* `split_type` will update balance for that `user_id`
* `expense_id` foreign key (indexed) references `expenses` table
* `user_id` foreign key (indexed) references `users` table

# `groups`
|column name   	|data type   	|details   	|
|---	|---	|---	|
|`id`   	|integer   	|not null, primary key   	|
| `name`  	|string   	|not null  	|
|`type`   	|string   	|not null  	|
|`created_at`   	|datetime   	|not null  	|
|`updated_at`   	|datetime   	|not null  	|

* `type` will just be Home, Trip, Couple, other as on the original site. Will be selected on Home by default on the form when creating a new group

# `group_users`
|column name   	|data type   	|details   	|
|---	|---	|---	|
|`id`   	|integer   	|not null, primary key   	|
| `group_id`  	|integer   	|not null, foreign key   	|
|`user_id`   	|integer   	|not null, foreign key  	|
|`created_at`   	|datetime   	|not null  	|
|`updated_at`   	|datetime   	|not null  	|

* joins table for all `users` in each of the `groups`
* `group_id` foreign key (indexed) references `groups` table
* `user_id` foreign key (indexed) references `users` table


# `friends`
|column name   	|data type   	|details   	|
|---	|---	|---	|
|`id`   	|integer   	|not null, primary key   	|
| `user_id`  	|integer   	|not null  	|
|`friend_id`   	|integer   	|not null  	|
|`created_at`   	|datetime   	|not null  	|
|`updated_at`   	|datetime   	|not null  	|

* databasse constraints so `user_id` and `friend_id` pair is unique so people can't friend each other more than once.