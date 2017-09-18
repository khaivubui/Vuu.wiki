### For `/messages` only. Auth actions are all static pages
* Root
  * App
    * SessionFormContainer `/signup`, `/login` (functions as both Sign Up and Log In form)
    * SidePannel (`ProtectedRoute`) `/`, `/channels/:channelId`, `/rooms/:roomId` (always renders, require logged in)
      * CurrentUserContainer
      * ChannelsContainer
      * RoomsContainer
    * MainAreaContainer (`ProtectedRoute`) `/`, `/channels/:channelId`, `/rooms/:roomId` (always renders, require logged in)
      * MessageFeed
      * MessageForm