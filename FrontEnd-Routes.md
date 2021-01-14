## Frontend Routes

Layout Organization:

+ App
     + Root
          + Navbar
          + Main component to render app's main items
          + footer (will be the audio player with continuous play)

***

+ `/`
    + Splash
+ `/login`
    + SessionForm
+ `/signup`
    + NewUserForm
+ `/search/track`
    + TrackIndex (filtered by user input)
          +TrackItem
+ `/user/userId`
    + ProfileComponent
         + Header (with user data, name, pic, banner)
         + TrackIndex
             + TrackItem
         + Followers
             + FollowerItem
         + Followers
             + FollowerItem
//If only showing a number of likes/follows/followers, should it be implemented inside the profile comp, or have its own route
+ `/user/userId/likes`
    + LikesComponent
+ `/song/new`
    + SongForm
+ `/song/songId`
    + TrackCommentIndex
         + TrackCommentItem
+ `/song/songId/edit`
    + SongForm


