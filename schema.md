# Database Schema

## `users`

| column name     | data type     | details                   |
|-----------------|---------------|---------------------------|
| id              | integer       | not null, primary key     |
| username        | string        | not null, indexed, unique |
| email           | string        | not null, indexed, unique |
| password_digest | string        | not null                  |
| session_token   | string        | not null, indexed, unique |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `questions`
| column name     | data type     | details                        |
|-----------------|---------------|--------------------------------|
| id              | integer       | not null, primary key          |
| title           | string        | not null, indexed, unique      |
| body            | text          | not null                       |
| author_id       | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* index on `title, unique: true`
* index on `author_id`
  * `author_id` references `users`

## `answers`
| column name     | data type     | details                        |
|-----------------|---------------|--------------------------------|
| id              | integer       | not null, primary key          |
| body            | text          | not null                       |
| question_id     | integer       | not null, indexed, foreign key |
| author_id       | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* index on `question_id`
  * `question_id` references `questions`
* index on `author_id`
  * `author_id` references `users`

## `comments`
| column name     | data type     | details                        |
|-----------------|---------------|--------------------------------|
| id              | integer       | not null, primary key          |
| body            | text          | not null                       |
| author_id       | integer       | not null, indexed, foreign key |
| commentable_id  | integer       | not null, indexed, foreign key |
| commentable_type| string        | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* index on `[commentable_type, commentable_id]`
  * `commentable_id` references `questions` and `answers`
* index on `author_id`
  * `author_id` references `users`

## `votes`
| column name     | data type     | details                        |
|-----------------|---------------|--------------------------------|
| id              | integer       | not null, primary key          |
| voter_id        | integer       | not null, indexed, foreign key |
| votable_id      | integer       | not null, indexed, foreign key |
| votable_type    | string        | not null, indexed              |
| up              | boolean       | default: false                 |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* index on `[votable_type, votable_id, voter_id], unique: true`
  * `votable_id` references `questions` and `answers`
  * `voter_id` references `users`

## `tags`
| column name     | data type     | details                        |
|-----------------|---------------|--------------------------------|
| id              | integer       | not null, primary key          |
| title           | string        | not null, indexed              |
| description     | text          |                                |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* index on `title, unique: true`

## `taggings`
| column name     | data type     | details                        |
|-----------------|---------------|--------------------------------|
| id              | integer       | not null, primary key          |
| tag_id          | integer       | not null, indexed, foreign key |
| question_id     | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* index on `[tag_id, question_id], unique: true`
  * `tag_id` references `tags`
* index on `question_id`
  * `question_id` references `questions`

## `views`
| column name     | data type     | details                        |
|-----------------|---------------|--------------------------------|
| id              | integer       | not null, primary key          |
| user_id         | integer       | indexed, foreign key           |
| question_id     | integer       | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* index on `user_id`
  * `user_id` references `users`
* index on `question_id`
  * `question_id` references `questions`
