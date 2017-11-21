```javascript
{
  entities: {
    channels: {
      1: {
        id: 1,
        name: "music",
        users: [1, 5, 6]
      },
      2: {
        id: 2,
        name: "art",
        users: [2, 7, 10]
      },
      3: {
        id: 3,
        name: "gaming",
        users: [3, 4, 8, 9]
      }
    },
    users: {
      11: {
        id: 11,
        stream_url: "https://examplestreamforwindows.com",
        stream_title: "exciting title",
        username: "windows",
        profile_picture: "exampleurl"
      }
      12: {
        id: 12,
        stream_url: "https://examplestreamformacintosh.com",
        stream_title: "exciting title",
        username: "macintosh",
        profile_picture: "exampleurl"
      },
      13: {
        id: 13,
        stream_url: "https://examplestreamforlinux.com",
        stream_title: "exciting title",
        username: "linux",
        profile_picture: "exampleurl"
      }
    }
  },
  irc: {
     1: {
       id: 1,
       user_id: 1,
     },
     2: {
       id: 2,
       user_id: 5,
     },
     3: {
       id: 3,
       user_id: 6
     }
  }
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: {
    currentUser: {
      id: 57,
      stream_url: "https://examplestream.com",
      stream_title: "",
      username: "blue_hawk",
      profile_picture: "exampleurl",
      followed_users: [5, 6, 7]
    }
  }
}
```