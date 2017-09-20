NOTES
Channels and rooms need to have messages array

# State Shape

4 top level reducers:
* `session` has only `currentUser`, which has user data of the logged in user
* `entities` has all data fetched from server
  * `entities.channels` is an object of all channels
  * `entities.rooms` is an object of all rooms
  * `entities.users` is an object of all users that has been fetched as part of fetching channels or rooms.
  * `entities.messages` is an object of all messages of all channels and all rooms
* `ui` has ui data
  * `ui.loading` boolean that helps with loading animation
  * `ui.channel_search_results` object of search results from a query
* `errors` is an array of whatever is being sent back from the server as errors (normally in an array)

```javascript
{
  session: {
    currentUser: {
      id: 2,
      username: 'khaivubui',
      displayname: 'Khai Bui',
      img_url: 'default_user_pfp.svg'
    }
  },
  entities: {
    channels: {
      1: {
        id: 1,
        channelname: 'app_academy',
        displayname: 'App Academy',
        member_ids: [1, 7],
        message_ids: []
      },
      2: {
        id: 2,
        channelname: 'nights_watch',
        displayname: "Night's Watch",
        member_ids: [2, 7],
        message_ids: [567, 568]
      }
    },
    rooms: {
      1: {
        id: 1,
        displayname: '',
        member_ids: [1, 7],
        message_ids: [22]
      }
    },
    users: {
      1: {
        id: 1,
        username: 'jon_snow',
        displayname: 'The White Wolf',
        img_url: 'white_wolf.svg'
      },
      2: {
        id: 2,
        username: 'khaivubui',
        displayname: 'Khai Bui',
        img_url: 'default_user_pfp.svg'
      },
      7: {
        id: 7,
        username: 'rick_sanchez',
        displayname: 'Pickle Rick',
        img_url: 'default_user_pfp.svg'
      }
    },
    messages: {
      567: {
        id: 567,
        userId: 1,
        contextType: 'channel',
        contextId: 2,
        body: 'Welcome to the Night\'s Watch',
        createdAt: '2017-01-01 12:10:05.123',
        updatedAt: '2017-01-01 12:10:05.123'
      },
      568: {
        id: 568,
        userId: 7,
        contextType: 'channel',
        contextId: 2,
        body: 'The *&$% is the Night\s Watch?',
        createdAt: '2017-01-01 12:15:05.123',
        updatedAt: '2017-01-01 12:15:05.123'
      },
      22: {
        id: 22,
        userId: 1,
        contextType: 'room',
        contextId: 1,
        body: 'Please be respectful in my channel',
        createdAt: '2017-01-01 12:22:05.123',
        updatedAt: '2017-01-01 12:22:05.123'
      }
    }
  },
  ui:{
    loading: false,
    channel_search_results: {}
  },
  errors:[
    'Message body cannot be blank'
  ]
}
```
