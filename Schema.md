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

* Indexed on: id, username, session_token
* Users have many: tracks, playlists, likes, comments, follows

# Tracks
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key, unique |
| title       | string     | not null              |
| owner_id    | integer    | not null, foreign_key              |
| run_time    | integer    | not null              |
| a_part_of_playlist| boolean   | not null              |
| playlist_id      | integer | not null, foreign_key              |
| created_at       | datetime   | not null              |
| updated_at       | datetime   | not null              |

* Indexed on: Track ID, title, owner_id, run_time, playlist_id
* Tracks have many: likes, comments
* Belongs_to: user
* Belongs_to: playlist

# Comments
| column name  | data type  | details               |
|--------------|------------|-----------------------|
| id           | integer    | not null, primary key |
| commenter_id | integer    | not null, foreign_key |
| track_id | integer    | not null, foreign_key |
| comment_text | string    | not null |
| created_at       | datetime   | not null              |
| updated_at       | datetime   | not null              |

* Index on: Comment ID, commenter_id, track_id
* Belongs_to: user 
* Belongs_to: track

# Likes
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| liker_id    | integer    | not null, foreign_key |
| track_id | integer    | not null, foreign_key |
| created_at       | datetime   | not null              |
| updated_at       | datetime   | not null              |

* Indexed on: Like ID, liker_id, track_id
* Belongs_to: user 
* Belongs_to: track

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

* Indexed on: Playlist ID, owner_id, title_playlist
* Belongs_to: user 
* Has_many: tracks

#Follows
| column name      | data type  | details               |
|------------------|------------|-----------------------|
| id               | integer    | not null, primary key |
| followee_id | integer    | not null, foreign_key |
| follower_id | integer    | not null, foreign_key |
| created_at       | datetime   | not null              |
| updated_at       | datetime   | not null              |

* Indexed on: Follow ID, followee ID, follower ID
* Belongs_to: user