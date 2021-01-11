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

Users have many: tracks, playlists, likes, comments
index on: id, username, session_token

# Tracks
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key, unique |
| title       | string     | not null              |
| owner_id    | integer    | not null, foreign_key              |
| run_time    | integer    | not null              |
| a_part_of_playlist| boolean   | not null              |
| playlist_id      | integer | not null              |
| created_at       | datetime   | not null              |
| updated_at       | datetime   | not null              |

Tracks have many: likes, comments
Belongs_to: user
Belongs_to: playlist

# Comments
| column name  | data type  | details               |
|--------------|------------|-----------------------|
| id           | integer    | not null, primary key |
| commenter_id | integer    | not null, foreign_key |
| track_id | integer    | not null, foreign_key |
| created_at       | datetime   | not null              |
| updated_at       | datetime   | not null              |

belongs_to: user 
belongs_to: track

# Likes
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| liker_id    | integer    | not null, foreign_key |
| track_id | integer    | not null, foreign_key |
| created_at       | datetime   | not null              |
| updated_at       | datetime   | not null              |

belongs_to: user 
belongs_to: track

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

belongs_to: user 
has_many: tracks

#Follows
| column name      | data type  | details               |
|------------------|------------|-----------------------|
| id               | integer    | not null, primary key |
| followed_user_id | integer    | not null, foreign_key |
| follower_user_id | integer    | not null              |
| created_at       | datetime   | not null              |
| updated_at       | datetime   | not null              |

