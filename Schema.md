## `user`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id `             | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email `          | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
|` updated_at  `    | datetime  | not null                  |
* 'has_many playlists'

## 'playlists'

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id `         | integer   | not null, primary key          |
| `name `       | string    | not null, unique               |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* 'user_id' is a foreign key pointing to 'user'
* 'belongs_to user'