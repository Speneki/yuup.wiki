`**User**`

| col             | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | int       | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


`**Reviews**`

| col         | data type | details  |
|-------------|-----------|----------|
| user_id     | integer   | not null |
| business_id | string    | not null |
| rating      | integer   | not null |
| body        | text      | not null |
| created at  | datetime  | not null |
| updated at  | datetime  | not null |