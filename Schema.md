### Users  
| column name         | data type | details                      |
|---------------------|-----------|------------------------------|
| email               | string    | null false, unique true      |
| username            | string    | null false,                  |
| password_digest     | string    | null false,                  |
| session_token       | string    | null false, unique true      |
| profile_picture     | string    | null false                   |
| friends             | string    | null false, array default [] |
| relationship_status | string    |                              |

Users do not need to have a unique username to view the site;
If a profile picture is not uploaded at sign up, a default will be applied
Users will have many posts 

### Comments 

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| user_id     | integer    | null false         |
| post_id     | integer    | null false |
| parrent_comment_id | integer   |           |
| body         | text| null false

Comments are made by users and are on posts

### Likes 

| column     | data_type | details    |
|------------|-----------|------------|
| user_id    | integer   | null false |
| post_id    | integer   |            |
| comment_id | integer   |            |

### Posts 

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | null false, primary key     |
| user_id     | integer   | null false                  |
| poster _id  | integer   | null false                 |
| title  | string    |                  |
| body  | text    | null false               |


### Friendships

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| user_id          | integer   | null false    |
| friend_id     | integer   | null false                  |
