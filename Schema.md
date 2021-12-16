|column name  	|data type  	|details   	|
|---	|---	|---	|
|id  	|integer   	|not null, primary key   	|
|name  	|string   	|not null   	|
|email  	|string   	|not null, unique   	|
|password_digest   	|string   	|not null   	|
|session_token   	|string   	|not null, unique   	|
|created_at   	|   	|datetime   	|not null
|updated_at   	|   	|datetime   	|not null