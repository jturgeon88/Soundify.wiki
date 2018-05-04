# React Component Hierarchy with Wireframes
## Functional Component Hierarchy
* `Root`
  * `App`
    * `Session`
    * `LeftNav`
    * `MainPage`
    * `MusicBar`

## Session
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`

## FriendsActivity
* FriendsActivity
  * Components:
    * FriendsListContainer + FriendsList
    * FindFriendsContainer + FindFriends

### MusicBar
* MusicBar
  * Components:
    * DisplayInfoContainer + DisplayInfo
    * PlayBarContainer + PlayBar
    * Volume

## MainPage
* MainPage
  * NavBar
    * Components:
      * HeaderLinksContainer + HeaderLinks
      * NewPlaylistContainer + NewPlaylist

  * Body
    * Components:
      * MainContentContainer + MainContent


    
