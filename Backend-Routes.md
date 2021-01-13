## HMTL

+ `GET /` `StaticPagesController#root`

## API Endpoints

## `users`
+ `GET /api/users` - returns user info of displayed tracks 
+ 'POST /api/users` - signing up a new user

## `session`
+ 'POST /api/session` - signing in a user, new session
+ 'DELETE /api/session` - signing out a user, end session

## `tracks`
+ 'GET /api/tracks` - show index of tracks to display, can be filtered 
+ 'GET /api/tracks/:id` - return track by its Id
+ 'GET /api/users/:user_id/tracks` - return tracks related to a specific user
+ 'POST /api/tracks` - create a new track
+ 'PATCH /api/tracks/:id` - edit a track by its Id
+ 'DELETE /api/tracks/:id` - delete a track by its Id




## `comments`
## `likes`
## `follows`


