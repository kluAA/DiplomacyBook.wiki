# Schema

## Users

Col | Type | Details
--- | --- | ---
**id** | integer | primary
**email** | string | not null, unique, indexed
**first_name** | string | not null
**last_name** | string | not null
**password_digest** | string | not null
**session_token** | string | not null, unique
**mobile_number** | integer | optional, unique
**birthday** | datetime | not null
**gender** | string | not null

## Posts

Col | Type | Details
--- | --- | ---
**id** | integer | primary
**body** | text | not null
**user_id** |integer| foreign, not null, indexed

## Comments
Col | Type | Details
--- | --- | ---
**id** | integer | primary
**body** | text | not null
**post_id** | integer | foreign, not null, indexed
**user_id** | integer | foreign, not null, indexed

## Likes
Col | Type | Details
--- | --- | ---
**id** | integer | primary
**user_id** | integer | foreign
**post_id** | integer | indexed
**comment_id | integer | indexed
