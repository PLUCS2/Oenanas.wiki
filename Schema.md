**USERS** 

| column name     | data type  | details                       |
|-----------------|------------|-------------------------------|
| id              | integer    | not null, primary key, unique |
| first_name      | string     | not null, index               |
| last_name       | string     | not null, index               |
| email           | string     | not null, index, unique       |
| company_id      | integer    | not null                      | 
| password_digest | string     | not null                      |
| session_token   | string     | not null, index, unique       |
| created_at 	  | datetime   | not null 	               |
| updated_at 	  | datetime   | not null 	               |


**TEAM** 

| column name | data type  | details                       |
|-------------|------------|-------------------------------|
| id          | integer    | not null, primary key, unique |
| company_id  | integer    | not null, index, foreign key  |
| timestamps  | timestamps | not null                      |


**TEAM MEMBERS** 

| column name | data type  | details                       |
|-------------|------------|-------------------------------|
| id          | integer    | not null, primary key, unique |
| user_id     | integer    | not null, index, foreign key  |
| team_id     | integer    | not null, index, foreign key  |
| timestamps  | timestamps | not null                      |


**PROJECTS**  

| column name | data type  | details                       |
|-------------|------------|-------------------------------|
| id          | integer    | not null, primary key, unique |
| title       | string     | not null                      |
| team_id     | integer    | not null, index, foreign key  |
| description | text       | not null                      |
| duedate     | date       | not null                      |
| timestamps  | timestamps | not null                      |


**TASKS**  

| column name    	| data type  	| details                       	|
|----------------	|------------	|-------------------------------	|
| id             	| integer    	| not null, primary key, unique 	|
| project_id     	| integer    	| not null, foreign key, index  	|
| user_id        	| integer    	| not null, index, foreign key  	|
| title          	| string     	| not null                      	|
| description    	| text       	| not null                      	|
| due_date       	| date       	| not null                      	|
| priority_level 	| string     	| not null, inclusive           	|
| progress       	| string     	| not null, inclusive           	|
| timestamps     	| timestamps 	| not null                      	|


**COLUMNS** 

| column name | data type  | details                       |
|-------------|------------|-------------------------------|
| id          | integer    | not null, primary key, unique |
| name        | string     | not null, index               |
| prev_id     | integer    | index                         |
| next_id     | integer    | index                         |
| timestamps  | timestamps | not null                      |
