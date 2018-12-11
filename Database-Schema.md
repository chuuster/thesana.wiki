

## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`fname`           | string    | 
`lname`           | string    | 
`email`           | string    | not null, index, unique
`password_digest` | string    | not null
`session_token`   | string    | not null
`created_at`      | datetime  | not null   
`updated_at`      | datetime  | not null   



## `projects`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`team_id`            | integer   | not null, foreign key
`name`            | string    | not null
`description`     | string    | 
`created_at`      | datetime  | not null   
`updated_at`      | datetime  | not null   

* `team_id` references the `id` in `teams` table

## `tasks`
column name     | data type | details
----------------|-----------|-----------------------
`id` 	            | integer	  | not null, primary key
`creator_id`	        | integer	  | not null, foreign key
`project_id`	        | integer	  | not null, foreign key
`name`	          | string	
`assignee_id`	    | integer	  | foreign key
`due_date`	      | datetime	
`description`	    | string	
`done`	          | boolean	  | not null, default: false
`created_at`	    | datetime	| not null
`updated_at`	    | datetime	| not null

* `creator_id` references the `id` in `users` table
* `project_id` references the `id` in `projects` table
* `assignee_id` references the `id` in `users` table


## `teams`
column name     | data type | details
----------------|-----------|-----------------------
`id` 	          | integer	    | not null, primary key
`name`	        | string	    | not null, indexed
`description`	  | string	
`created_at`	  | datetime	  | not null
`updated_at`	  | datetime	  | not null




## `team_memberships`
column name     | data type | details
----------------|-----------|----------------------- 
`id`	          | integer	    | not null, primary key
`user_id`	      | integer	    | not null, foreign_key
`team_id`	      | integer	    | not null, foreign_key

* `user_id` references the `id` in `users` table
* `team_id` references the `id` in `teams` table
