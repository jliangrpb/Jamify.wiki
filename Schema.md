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
* `has_many playlists`

## `playlists`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id `         | integer   | not null, primary key          |
| `name `       | string    | not null, unique               |
| `user_id`     | integer   | not null, indexed, foreign key |
| `img_url`     | string    |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` is a foreign key pointing to `user`
* `belongs_to user`
* `has_many songs`

## `songs`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null                       |
| `album_id`    | integer   | not null, indexed, foreign key |
| `song_url`    | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `album_id` is a foreign key pointing to an `album`
* `belongs_to album`
* `belongs_to artists`

## `playlist songs`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| playlist_id | integer   | not null, indexed, foreign key |
| song_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `playlist_id` points to `playlists`
* `song_id` points to `songs`
* `belongs_to playlists`
* `belongs_to songs`

## `albums`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed              |
| artist_id   | integer   | not null, indexed, foreign key |
| img_url     | string    |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `artist_id` points to `artists`
* `belongs_to artist`
* `has_many songs`

## `artists`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| img_url     | string    |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* `has_many albums`
* `has_many songs through albums` 