# Users Table
| column name     | data type    | details               |
|-----------------|--------------|-----------------------|
| id              | integer      | not null, primary key |
| username        | string       | notnull, unique       |
| password_digest | string       | not null, unique      |
| session_token   | string       | not null, unique      |
| profile_pic     | string (url) | not null              |
| profile_banner  | string (url) | not null              |

# Tracks
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| title       | string     | not null              |
| owner_id    | integer    | not null              |
| run_time    | integer    | not null              |