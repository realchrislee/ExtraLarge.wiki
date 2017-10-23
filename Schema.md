# Database Schema
## users
|column name | data type | details | 
| --- | --- | --- | 
| id | integer | not null, primary key | 
| username | string | not null, indexed |
| email | string | not null, indexed, unique | 
| img_url | string | not null | 
| password_digest | string | not null | 
| session_token | string | not null, indexed, unique | 
| created_at | datetime | not null | 
| updated_at | datetime | not null | 

## stories
|column name | data type | details | 
| --- | --- | --- | 
| id | integer | not null, primary key | 
| title | string | not null, indexed | 
| body | text | not null | 
| author_id | integer | not null, indexed, foreign key | 
| created_at | datetime | not null | 
| updated_at | datetime | not null | 

* author_id references users

## followed_stories
|column name | data type | details | 
| --- | --- | --- | 
| id | integer | not null, primary key | 
| story_id | integer | not null, indexed, foreign key | 
| follower_id | integer | not null, indexed, foreign key | 
| followee_id | integer | not null, indexed, foreign key | 

* story_id references stories
* follower_id references users 
* followee_id references users

## liked_stories
|column name | data type | details | 
| --- | --- | --- | 
| id | integer | not null, primary key | 
| liker_id | integer | not null, indexed, foreign key | 
| story_id | integer | not null, indexed, foreign key | 

* liker_id references users 
* story_id references stories

## comments
|column name | data type | details | 
| --- | --- | --- | 
| id | integer | not null, primary key | 
| body | text | not null | 
| story_id | integer | not null, indexed, foreign key | 
| parent_id | integer | allow nil, indexed, foreign key | 

* story_id references stories
* parent_id references comments