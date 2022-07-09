## `users`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`first_name` | string | not null
`last_name` | string |
`pronouns` | string | select from 3
`headline` | string |
`about` | string |
`industry` | string |
`Location_country_region` | string |
`Location_postcode` | string |
`Location_city` | string |
`created_at` | datetime | not null
`updated_at` | datetime | not null

- index on email, unique: true
- index on session_token, unique: true
- has_many jobs
- has_many educations
- has_many connections 
- has_many posts
- has_many comments

## `experiences`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`title` | string | not null, indexed
`company_name` | string | not null
`employment_type` | string | not null
`location` | string | not null
`start_date` | date | not null
`end_date` | date | not null
`headline` | string | not null
`current_position` | string | not null
`about_me` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

- user_id references users
- index on user_id
- belongs_to user

## `educations`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`school` | string | not null
`degree` | string | not null
`location` | string | not null
`start_date` | date | not null
`end_date` | date | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

- user_id references users
- index on user_id
- belongs_to user

## `connections`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`user1_id` | integer | not null, indexed, foreign key
`user2_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

- user1_id references users
- user2_id references users
- index on user1_id
- index on user2_id

## `posts`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`title` | string | not null
`body` | string | not null
`author_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

- author_id references users
- index on author_id
- belongs_to user
- has_many comments
- has_many likes

## `comments`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`title` | string | not null
`body` | string | not null
`parent_comment_id` | integer | self-reference foreign key
`post_id` | integer | not null, indexed, foreign key
`author_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

- post_id references posts
- author_id references users
- index on post_id
- index on author_id
- belongs_to user
- belongs_to post
- has_many likes
- has_one parent comment

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`body` | string | not null
`author_id` | integer | not null, indexed, foreign key
`post_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null


## `postLikes`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`post_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

- user_id references users
- post_id references posts 
- index on user_id
- index on post_id
- belong_to user
- belong_to post


## `comment_likes`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`comment_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

- user_id references users
- comment_id references comments 
- index on user_id
- index on comment_id
- belong_to user
- belong_to comment

## `messages`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`from_user_id` | integer | not null, indexed, foreign key
`to_user_id` | integer | not null, indexed, foreign key
`title` | string | not null
`body` | string | not null

- from_user_id and to_user_id references users
- index on from_user_id and to_user_id 
- belong_to user