## User

| col             | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | int       | not null, primary key     |
| first Name      | string    | not null                  |
| last Name       | string    | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

index on `email, unique: true`
index on `session_token, unique:true`

## Shops

| col        | data type | details     |
|------------|-----------|-------------|
| user_id    | integer   | null: false |
| shop_name  | string    | null: false |
| address    | string    | null: false |
| longitude  | float     | null: false |
| latitude   | float     | null: false |
| number     | integer   | null: false |
| website    | string    | null: false |
| price      | integer   | null: false |
| created_at | datetime  |             |
| updated_at | datetime  |             |

`user_id` references `users`

## Reviews

| col         | data type | details  |
|-------------|-----------|----------|
| user_id     | integer   | not null |
| business_id | string    | not null |
| rating      | integer   | not null |
| body        | text      | not null |
| created at  | datetime  | not null |
| updated at  | datetime  | not null |

`user_id` references `users`
`business_id` references `business_id`