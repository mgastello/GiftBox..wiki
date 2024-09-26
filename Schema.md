# Postgres Database Schema

## `users`

|**column name**|**data type**|**details**|
|---|---|---|
|`id`|bigint|not null, primary key|
|`first_name`|string|not null|
|`last_name`|string|not null|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many wishlists`
* `has_many wishlist_items`
* `has_many followers`
* `has_many following`

## `follows`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|bigint|not null, primary key|
|`follower_id`|bigint|not null, foreign key|
|`followee_id`|bigint|not null, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `follower_id references users`
* `followee_id references users`
* index on `[:follower_id, :followee_id], unique: true`
* index on `follower_id`
* index on `followee_id`
* `belongs_to user`

## `wishlists`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|bigint|not null, primary key|
|`user_id`|bigint|not null, foreign key|
|`name`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `user_id references users`
* index on `[:user_id, :name], unique: true`
* `belongs_to user`
* `has_many wishlist_items`

## `wishlist_items`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|bigint|not null, primary key|
|`name`|string|not null|
|`url`|text||
|`price`|float|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `belongs_to wishlist`