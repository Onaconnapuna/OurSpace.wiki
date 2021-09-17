Users Table 

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| username       | string    | not null                  |
| password_diges | string    | not null                  |
| session_token  | string    | not null, indexed, unique |