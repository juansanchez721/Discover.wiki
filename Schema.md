# Users Table
| column name     | data type    | details               |
|-----------------|--------------|-----------------------|
| id              | integer      | not null, primary key |
| username        | string       | notnull, unique       |
| password_digest | string       | not null, unique      |
| session_token   | string       | not null, unique      |
| profile_pic     | string (url) | not null              |
| profile_banner  | string (url) | not null              |
| created_at       | datetime   | not null              |
| updated_at       | datetime   | not null              |

# Tracks
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| title       | string     | not null              |
| owner_id    | integer    | not null, foreign_key              |
| run_time    | integer    | not null              |
| created_at       | datetime   | not null              |
| updated_at       | datetime   | not null              |

# Comments
| column name  | data type  | details               |
|--------------|------------|-----------------------|
| id           | integer    | not null, primary key |
| commenter_id | integer    | not null, foreign_key |
| created_at       | datetime   | not null              |
| updated_at       | datetime   | not null              |
# Likes

| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| liker_id    | integer    | not null, foreign_key |
| created_at       | datetime   | not null              |
| updated_at       | datetime   | not null              |

#Playlist
| column name      | data type  | details               |
|------------------|------------|-----------------------|
| id               | integer    | not null, primary key |
| owner_id         | integer    | not null, foreign_key |
| number_of_tracks | integer    | not null              |
| title_playlist   | string     | not null              |
| total_time       | integer    | not null              |
| created_at       | datetime   | not null              |
| updated_at       | datetime   | not null              |
