# React Component Hierarchy

## Functional component hierarchy
   * `Root`
      * `App`
         * `NavBar`
         * `SideBar`
         * `MainPage`

## NavBar
   * Components:
      * `SessionButtonsContainer` + `SessionButtons`
         * State: `session`
      * `SearchBarIndexContainer` + `SearchBarIndex`
         * State: `channels`, `users`
         * Components: 
            * `SearchBarIndexItem`

## SideBar
   * `FollowIndexContainer` + `FollowIndex`
      * State: `session`, `users`
      * Components:
         * `FollowIndexItem`
            * State: `users[:id]`, `channels[:id]`

## Channels
   * `ChannelIndexContainer` + `ChannelIndex`
      * Route: `/#/directory`
      * State: `channels`
      * Components: 
         * `ChannelIndexItem` 
            * `channels[:id]` , `users`, `ui`
   * `UserIndexContainer` + `UserIndex`
      * Route: `/#/directory/channels/[:id]`
      * State: `channels[:id]`, `users`
      * Components:
         * `UserIndexItem`
            * `channels[:id]`, `users[:id]`, `ui`
   * `UserShowContainer` + `UserShow`
      * Route: `/#/users/[:id]`
      * State: `channels[:id]`, `users[:id]`, `irc[:id]`
## Session
   * `SessionFormContainer` + `SessionForm`
      * Route: `/#/`
      * State: `errors.login`