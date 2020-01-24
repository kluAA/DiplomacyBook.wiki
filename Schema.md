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
**birthday** | datetime | 
**gender** | string |

## Posts

Col | Type | Details
--- | --- | ---
**id** | integer | primary
**body** | text | not null
**author_id** |integer| foreign, not null, indexed

## Comments
Col | Type | Details
--- | --- | ---
**id** | integer | primary
**body** | text | not null
**post_id** | integer | foreign, not null, indexed
**author_id** | integer | foreign, not null, indexed

## Likes
