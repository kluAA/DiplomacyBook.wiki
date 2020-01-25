# Schema

## Users

Name | Type | Details
--- | --- | ---
**id** | integer | primary
**email** | string | not null, unique, indexed
**first_name** | string | not null
**last_name** | string | not null
**password_digest** | string | not null
**session_token** | string | not null, unique
**birthday** | datetime | not null
**gender** | string | not null

* has many `posts`
* has many `friends` 
* has many `shared_friends` (friends of friends)
* has many `liked_posts` and `liked_comments`

## Posts

Col | Type | Details
--- | --- | ---
**id** | integer | primary
**body** | text | not null
**privacy** | text | not null, default: public
**user_id** |integer| foreign, not null, indexed

* `belongs to a `user`
* has many `comments`


## Comments
Col | Type | Details
--- | --- | ---
**id** | integer | primary
**body** | text | not null
**post_id** | integer | foreign, not null, indexed
**user_id** | integer | foreign, not null, indexed

* belongs to `post` and a `user`


## Likes
Col | Type | Details
--- | --- | ---
**id** | integer | primary
**user_id** | integer | foreign, not null, indexed
**post_id** | integer | foreign, indexed
**comment_id** | integer | foreign, indexed

* belongs to a `user`
* belongs to a `post` or a `comment` (exclusive)

## Friendships
Col | Type | Details
--- | --- | ---
**id** | integer | 
**user_id** | integer | foreign, not null, indexed, unique constraint
**friend_id** | integer | foreign, not null, indexed, unique constraint

* joins table for friendships

## Bonuses To Be Implemented Later
* Pictures
* Messages
* Notifications
* Events