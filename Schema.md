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

* index on name (when adding users to groups, looks for users by name)
* index on session_token

# `expenses`
|column name   	|data type   	|details   	|
|---	|---	|---	|
|`id`   	|integer   	|not null, primary key   	|
| `description`  	|string   	|not null   	|
|`amount`   	|float   	|not null   	|
|`split_option`   	|string   	|not null   	|
|`payer_id`   	|integer   	|not null   	|
|`date`   	|datetime   	|not null   	|

* split option is split equally by default (additional options can be by exact amounts, percentage or shares)
* expense will have a user who paid (`payer_id`), there will be a joins table that connects all users that will owe the payer.
