# Back End
## General
* GET `/` Splash Page
* GET `/users/new` Sign up form
* POST `/users` user creation action (also signs in and redirects to `/messages`)
* GET `/session/new` Sign in form
* POST `/session` user sign in action (also redirects to `/messages`)
* DELETE `/session` user sign out action (to be used by React app, redirects to `/session/new`)
* `/messages` Where the React app lives
## API
### Rooms
* GET `/api/rooms` get all rooms that `current_user` belongs to. A room can be a DM (2 users room) or group chat. Rooms are different from channels in that anyone can invite people to a room, and a person cannot be forcefully removed from a room. A room doesn't need to have a room name.
* GET `/api/rooms/:room_id` get information about a specific room.
### Channels
* GET `/api/channels` get all channels that `current_user` belongs to. A channel is different in that only an admin can add people, and admin can remove people. A channel needs a `channelname`
* GET `/api/channels/:channel_id` get information about a specific channel.
***
# Front End