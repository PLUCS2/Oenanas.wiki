**USERS** 

| column name     | data type  | details                       |
|-----------------|------------|-------------------------------|
| id              | integer    | not null, primary key, unique |
| first_name      | string     | not null, index               |
| last_name       | string     | not null, index               |
| email           | string     | not null, index, unique       |
| role            | string     | not null                      | 
| about_me        | text       |                               | 
| pronouns        | string     | not null                      | 
| password_digest | string     | not null                      |
| session_token   | string     | not null, index, unique       |
| created_at 	  | datetime   | not null 	               |
| updated_at 	  | datetime   | not null 	               |


**TEAM** 

| column name | data type  | details                       |
|-------------|------------|-------------------------------|
| id          | integer    | not null, primary key, unique |
| description | text       | not null                      |
| created_at  | datetime   | not null 	                   |
| updated_at  | datetime   | not null 	                   |


**TEAM MEMBERS** 

| column name | data type  | details                       |
|-------------|------------|-------------------------------|
| id          | integer    | not null, primary key, unique |
| user_id     | integer    | not null, index, foreign key  |
| team_id     | integer    | not null, index, foreign key  |
| created_at  | datetime   | not null 	                   |
| updated_at  | datetime   | not null 	                   |


**PROJECTS**  

| column name | data type  | details                       |
|-------------|------------|-------------------------------|
| id          | integer    | not null, primary key, unique |
| title       | string     | not null                      |
| team_id     | integer    | not null, index, foreign key  |
| owner_id    | integer    | not null, index, foreign key  |
| description | text       | not null                      |
| duedate     | date       | not null                      |
| created_at  | datetime   | not null 	                   |
| updated_at  | datetime   | not null 	                   |


**TASKS**  

| column name    	| data type  	| details                       	|
|----------------	|------------	|-------------------------------	|
| id             	| integer    	| not null, primary key, unique 	|
| project_id     	| integer    	| not null, foreign key, index  	|
| assigned_id        	| integer    	| not null, index, foreign key  	|
| creator_id        	| integer    	| not null, index, foreign key  	|
| section_id        	| integer    	| not null, index, foreign key  	|
| prev_id        	| integer    	| not null, index, foreign key  	|
| next_id        	| integer    	| not null, index, foreign key  	|
| title          	| string     	| not null                      	|
| description    	| text       	| not null                      	|
| due_date       	| date       	| not null                      	|
| priority_level 	| string     	| not null, inclusive           	|
| progress       	| string     	| not null, inclusive           	|
| created_at            | datetime      | not null 	                        | 
| updated_at            | datetime      | not null 	                        |


**SECTIONS** 

| column name | data type  | details                       |
|-------------|------------|-------------------------------|
| id          | integer    | not null, primary key, unique |
| name        | string     | not null, index               |
| prev_id     | integer    | index                         |
| next_id     | integer    | index                         |
| created_at  | datetime   | not null 	                   |
| updated_at  | datetime   | not null 	                   |
