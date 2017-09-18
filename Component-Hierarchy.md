* Root (wraps App with `Provider` and `HashRouter`)
  * App
    * `Route path='/'` Splash
    * `Route path='/signup'` SessionFormContainer
    * `Route path='/login'` SessionFormContainer
    * `Route path='/messages` Messages (`ProtectedRoute`, redirect to `/` if not logged in)
      * SidePannel
        * CurrentUserContainer
        * ChannelsContainer
        * RoomsContainer
      * MainAreaContainer
        * MessageFeed
        * MessageForm