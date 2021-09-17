###Users Table 

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| username       | string    | not null                  |
| password_diges | string    | not null                  |
| session_token  | string    | not null, indexed, unique |

Users do not need to have a unique username to view the site

###Comments Table

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | string    | not null, unique          |
| profile_id  | string    | not null, indexed, unique |

Comments are made by users and are on posts

### Profile

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | string    | not null, unique          |

Users can only have one profile

### Posts 

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | string    | not null                  |
| profile_id  | string    | not null, indexed, unique |

Users can make posts