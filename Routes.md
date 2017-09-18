Ensure this is entirely a SPA. Moves routes to frontend.

# Back End
## General
* GET `/` Where the app lives
## API
### Auth
* POST `/api/users` Sign Up action. On success, log in and `render :show`, which is simply `json.partial! 'api/users/user', user: @user`. On failure, `render json: ` with the errors and `status: 422`
* POST `/api/session` user Log In action. On sucess, log in and `render :show`, which is simply `json.partial! 'api/users/user', user: @user`. On failure, `render json: ` with the errors and `status: 422`
* DELETE `/api/session` user sign out action. On success, log out and `render json: {}`. On failure, `render json: ['No session exists'], status: 404`
### Rooms
* GET `/api/rooms` get all rooms that `current_user` belongs to. A room can be a DM (2 users room) or group chat. Rooms are different from channels in that anyone can invite people to a room, and a person cannot be forcefully removed from a room. A room doesn't need to have a room name.
* GET `/api/rooms/:id` get information about a specific room, including all `messages`
* POST `/api/rooms/` create a new room
* PATCH `/api/rooms/:id` update a room (can be used for a user to add another user into the room, or for a user to leave a room they're in)
* No DELETE path. Rooms are deleted if no one is in the room. This logic is checked within `Api::RoomsController#update`
### Channels
* GET `/api/channels` get all channels that `current_user` belongs to. A channel is different in that only an admin can add people, and admin can remove people. A channel needs a `channelname`
* GET `/api/channels/:id` get information about a specific channel, including all `messages`
* POST `/api/channels/` create a new channel
* PATCH `/api/channels/:id` update a channel (can be used to add user or remove user)
* DELETE `/api/channels/:id` delete a channel
***
# Front End
* `/` Landing page
  * If `window.currentUser`, render only the side panel with 2 lists, one of the `channels` and one of the `rooms`
  * If `!window.currentUser`, render logo with 2 buttons to Sign Up or Log In
* `/signup` (`AuthRoute`) Sign Up form 
* `/login` (`AuthRoute`) Log In form 
* `/channels/:id` (`ProtectedRoute`) Viewing a specific channel (message history and input field) 
* `/rooms/:id` (`ProtectedRoute`) Viewing a specific room (message history and input field)