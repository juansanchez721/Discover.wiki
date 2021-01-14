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
+ `/search
    + TrackIndex (filtered by user input)
          +TrackItem
+ `/user/userid`
    + ProfileComponent
         + Header (with user data, name, pic, banner)
         + TrackIndex
                + TrackItem
         + Followers
                + FollowerItem
         + Followers
                + FollowerItem
+ `/song/new`
    + NewSongForm