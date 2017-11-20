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
        username: "windows"
      }
      12: {
        id: 12,
        irc_id: 12,
        username: "macintosh"
      },
      13: {
        id: 13,
        irc_id: 13,
        username: "linux"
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
      username: "blue_hawk",
      followed_users: [5, 6, 7]
    }
  }
}
```