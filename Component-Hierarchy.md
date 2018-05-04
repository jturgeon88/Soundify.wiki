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
  * State: `errors.login`

![session form](https://github.com/jturgeon88/Soundify/blob/master/images/10-SessionForm.jpg)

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


    
