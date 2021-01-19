## HMTL

+ `GET /` `StaticPagesController#root`

## API Endpoints

## `users`
+ `GET /api/users` - returns user info of displayed tracks 
+ `GET /api/users/:id` - user show page with tracks, follows
+ `POST /api/users` - signing up a new user
+ `PATCH /api/users/:id` - editing a user's profile


## `session`
+ `POST /api/session` - signing in a user, new session
+ `DELETE /api/session` - signing out a user, end session

## `tracks`
+ `GET /api/tracks` - show index of tracks to display, can be filtered 
+ `GET /api/tracks/:id` - return track by its Id
+ `GET /api/users/:user_id/tracks` - return tracks related to a specific user
+ `POST /api/tracks` - create a new track
+ `PATCH /api/tracks/:id` - edit a track by its Id
+ `DELETE /api/tracks/:id` - delete a track by its Id

## `comments`
+ `POST /api/comment` - create a comment on a track
+ `Delete /api/likes/:id` - delete a comment

## `likes`
+ `POST /api/likes` - like a track
+ `DELETE /api/likes/:id` - unlike a track


## `follows`
+ `POST /api/follows` - follow a user
+ `DELETE /api/follows/:id` - unfollow a user


//NOTE: Not sure if Follows or Likes need a GET route. ex) show all the follows a user has or all the likes a track has.

