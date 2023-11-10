# Database Schema (Postgres SQL)

## [`Users`](https://github.com/junjason/Facebook_Clone/wiki/Schema#Users)
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `first_name`      | string    | not null, indexed         |
| `last_name`       | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `phone_number`    | string    | indexed, unique           |
| `birthday`        | string    | not null                  |
| `gender`          | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* `has_many :friend_connections (inverse of :user)`
* `has_many :friends_of (inverse of :friend in friends table)`
* `has_many :posts_created (inverse of :author in posts table)`
* `has_many :wall_posts (inverse of :user_wall in posts table)`
* `has_many :comments`
* `has_many :posts`
* `has_many :likes`
* `has_many :likers`


## [`Friends`](<https://github.com/junjason/Facebook_Clone/wiki/Schema#Friends>)
| column name   | data type            | details                        |
|---------------|----------------------|--------------------------------|
| `id`          | bigint               | not null, primary key          |
| `user_id`     | references (bigint)  | not null, indexed, foreign key |
| `friend_id`   | references (bigint)  | not null, indexed, foreign key |
| `created_at`  | datetime             | not null                       |
| `updated_at`  | datetime             | not null                       |
* `important: add_index on [user_id, friend_id], unique: true`
* `user_id` and `friend_id` is a foreign key to `users` table
* `belongs_to :user` 
* `belongs_to :friend`


## [`Posts`](https://github.com/junjason/Facebook_Clone/wiki/Schema#Posts)
| column name    | data type            | details                        |
|----------------|----------------------|--------------------------------|
| `id`           | bigint               | not null, primary key          |
| `body`         | text                 | not null                       |
| `author_id`    | references (bigint)  | not null, indexed, foreign key |
| `user_wall_id` | references (bigint)  | not null, indexed, foreign key |
| `created_at`   | datetime             | not null                       |
| `updated_at`   | datetime             | not null                       |
* `author_id` is foreign key to table `users`
* `user_wall_id` is foreign key to table `users`
* `belongs_to :author`
* `belongs_to :user_wall`
* `has_many :likes, as: :likeable` 
* `has_many :comments`

## [`Comments`](https://github.com/junjason/Facebook_Clone/wiki/Schema#Comments)
| column name         | data type            | details                        |
|---------------------|----------------------|--------------------------------|
| `id`                | bigint               | not null, primary key          |
| `body`              | text                 | not null                       |
| `commenter_id`      | references (integer) | not null, indexed, foreign key |
| `parent_comment_id` | references (integer) | indexed, foreign key           |
| `post_id`           | references (integer) | not null, indexed, foreign key |
| `created_at`        | datetime             | not null                       |
| `updated_at`        | datetime             | not null                       |
* `commenter_id` is foreign key to table `users`
* `parent_comment_id` is foreign key to table `comments` (commenting on comments)
* `post_id` is foreign key to table `posts`
* `belongs_to :commenter`
* `belongs_to :parent_comment (unless is parent comment)`
* `belongs_to :post` 
* `has_many :likes, as: :likeable` 


## [`Likes`](<https://github.com/junjason/Facebook_Clone/wiki/Schema#Likes>)
| column name        | data type           | details                        |
|--------------------|---------------------|--------------------------------|
| `id`               | bigint              | not null, primary key          |
| `likeable_id`      | references (bigint) | not null, indexed, foreign key |
| `likeable_type`    | string              | not null                       |
| `liker_id`         | references (bigint) | not null, indexed, foreign key |
| `created_at`       | datetime            | not null                       |
| `updated_at`       | datetime            | not null                       |
* `likeable` is a polymorphic association, `likeable_id` is foreign key to table `likeable_type`
* `liker_id` is a foreign key to table `users`
* `belongs_to :commentable, polymorphic: true`
* `belongs_to :liker (inverse_of :likes in users)`


