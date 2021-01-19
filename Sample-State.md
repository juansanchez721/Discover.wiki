```js
{
entities {
    users {
        1: {
            id: 1,
            username: "user1",
            email: 'user1@gmail.com',
            numSongs: 0
        },
        2: {
            id: 2,
            username: "user2",
            email: 'user2@gmail.com',
            numSongs: 0
        }
        3: {
            id: 3,
            username: "user3",
            email: 'user3@gmail.com',
            numSongs: 1
        }
        4: {
            id: 4,
            username: "user4",
            email: 'user4@gmail.com',
            numSongs: 2
        }
    }

    Tracks:{
        1{
            id: 1,
            title: "user4Song",
            ownerId: "user4",
            runTime: 180 (seconds),
            playlist_id: null,
            //No playlist info added yet
        }
        2{
            id: 2,
            title: "user4'sSecondSong",
            ownerId: "user4",
            playlist_id: null,
            runTime: 240 (seconds),
            //No playlist info added yet
        }
        3{
            id: 3,
            title: "user3Song",
            ownerId: "user3",
            runTime: 60 (seconds),
            //No playlist info added yet
        }

    }

    Comments:{
        1{
            id: 1,
            commenterId: User2(2)
            trackId: user4Song(1)
            commentText: "Wow I very much like this song",
        }
        2{
            id: 2,
            commenterId: User1(1)
            trackId: user4Song(1)
            commentText: "Say less"
        }
        3{
            id: 3,
            commenterId: User3(3)
            trackId: user4Song(1)
            playlist_id: null,
            commentText: "#ishlit"
        }
    }
    TrackLikes:{
        1 {
            id: 1,
            likerId: User1
            trackId: user4Song(1)
        }
        2 {
            id: 2,
            likerId: User2
            trackId: user4Song(1)
        }
        3 {
            id: 3,
            likerId: User3
            trackId: user4Song(2)
        }
    }


    Follows:{
        1:{
            id: 1
            followeeId: User4
            followerId:User1(1)
        }
        2:{
            id: 2
            followeeId: User4
            followerId:User1(2)
        }
        3:{
            id: 3
            followeeId: User1
            followerId:User1(4)
        }

    }
}

ui:{
    loading: true/false,
    modal: true/false,
    player: true/false
},

errors:{
    login: ["Please enter a valid username/Please enter your password again."],
    uploadingSong: ["Please fill out all required fields to upload media."],
    comments: ["Please add text to post a comment"],
},

session: {
    session: {currentUserID: User1(1)}
},


}


```