```javascript
{
  entities: {
    channels: {
      1: {
        id: 1,
        name: "music",
        users: {
           1: { 
              id: 1,
              username: "black_crow",
              stream_title: "exciting title",
              profile_picture: "picture_url"
           },
           5: { 
              id: 5,
              username: "red_cardinal",
              stream_title: "exciting title",
              profile_picture: "picture_url"
           },
           6: { 
              id: 6,
              username: "yellow_canary",
              stream_title: "exciting title",
              profile_picture: "picture_url"
           }
        }
      },
      2: {
        id: 2,
        name: "art",
        users: {...}
      },
      3: {
        id: 3,
        name: "gaming",
        users: {...}
      }
    },
    users: {
      11: {
        id: 11,
        irc_id: 11,
        stream_url: "https://examplestreamforwindows.com",
        stream_title: "exciting title",
        username: "windows",
        profile_picture: "exampleurl"
      }
      12: {
        id: 12,
        irc_id: 12,
        stream_url: "https://examplestreamformacintosh.com",
        stream_title: "exciting title",
        username: "macintosh",
        profile_picture: "exampleurl"
      },
      13: {
        id: 13,
        irc_id: 13,
        stream_url: "https://examplestreamforlinux.com",
        stream_title: "exciting title",
        username: "linux",
        profile_picture: "exampleurl"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: {
    currentUser: {
      id: 57,
      irc_id: 57,
      stream_url: "https://examplestream.com",
      stream_title: "",
      username: "blue_hawk",
      profile_picture: "exampleurl",
      followed_users: [5, 6, 7]
    }
  }
}
```