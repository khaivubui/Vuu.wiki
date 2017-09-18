* Root
  * App
    * `Route path='/'` Splash
    * `Route path='/signup'` SessionFormContainer
    * `Route path='/login'` SessionFormContainer
    * `Route path='/messages` Messages
      * SidePannel (`ProtectedRoute`) `/`, `/channels/:channelId`, `/rooms/:roomId` (always renders, require logged in)
        * CurrentUserContainer
        * ChannelsContainer
        * RoomsContainer
      * MainAreaContainer (`ProtectedRoute`) `/`, `/channels/:channelId`, `/rooms/:roomId` (always renders, require logged in)
        * MessageFeed
        * MessageForm