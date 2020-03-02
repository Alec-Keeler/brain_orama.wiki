# **Database Schema**

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null, indexed         |
| last_name       | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated-at      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `subjects`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| name              | string    | not null             |

## `decks`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null,                      |
| description | string    | not null                       |
| subject_id    | integer   | not null, indexed, foreign key |
| creator_id  | integer   | not null, indexed, foreign key |

* `subject_id` references `subjects`
* `creator_id` references `users`
* index on `[:class_id, :creator_id]`

## `cards`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| question    | string    | not null,                      |
| answer      | string    | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| deck_id     | integer   | not null, indexed, foreign key |

* `deck_id` references `decks`
* `author_id` references `users`
* index on `[:deck_id, :author_id]`

## `studied_decks`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| deck_id    | integer   | not null, indexed, foreign key |
| user_id     | integer   | not null, indexed, foreign key |
| progress     | integer   | not null|


* `deck_id` references `decks`
* `user_id` references `users`
* index on `[:deck_id, :user_id]`
* joins table to track what decks a user is studying and their progress