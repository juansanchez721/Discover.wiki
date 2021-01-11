# Users Table
| column name     | data type    | details               |
|-----------------|--------------|-----------------------|
| id              | integer      | not null, primary key |
| username        | string       | notnull, unique       |
| password_digest | string       | not null, unique      |
| session_token   | string       | not null, unique      |
| profile_pic     | string (url) | not null              |
| profile_banner  | string (url) | not null              |