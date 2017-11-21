```javascript
{
  entities: {
    channels: {
      1: {
        id: 1,
        users: [1, 5, 6, 10]
      },
      2: {
        id: 2,
        users: [2, 3, 8]
      },
      3: {
        id: 3,
        users: [4, 7, 9]
      }
    },
    users: {
      11: {
        id: 11,
        irc_id: 11,
        stream_url: "https://examplestreamforwindows.com",
        username: "windows",
        profile_picture: "exampleurl"
      }
      12: {
        id: 12,
        irc_id: 12,
        stream_url: "https://examplestreamformacintosh.com",
        username: "macintosh",
        profile_picture: "exampleurl"
      },
      13: {
        id: 13,
        irc_id: 13,
        stream_url: "https://examplestreamforlinux.com",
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
      username: "blue_hawk",
      profile_picture: "exampleurl",
      followed_users: [5, 6, 7]
    }
  }
}
```