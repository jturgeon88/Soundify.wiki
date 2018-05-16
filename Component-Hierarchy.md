# React Component Hierarchy with Wireframes
## Functional Component Hierarchy
* `Root`
  * `App`
    * `Session`
    * `LeftNav`
    * `MusicBar`
    * `MainPage`


## Session
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.login`

![session form](https://github.com/jturgeon88/Soundify/blob/master/images/10-SessionForm.jpg)

## LeftNav
* `SessionButtonsContainer` + `SessionButtons`
  * State: `session`

## MusicBar
* `MusicBar`
  * State: `songs[:id]`
  * Components:
    * `NowPlayingContainer` + `NowPlaying`
    * `PlayBarContainer` + `PlayBar`

**NOTE**: The following components are rendered inside `MainPage`

## MusicSearch
* `MusicSearchIndexContainer` + `MusicSearchIndex`
  * Routes: `/#/search/results`
  * State: `ui`
  * Components: 
    * `MusicSearchIndexItem`
    * State: none (will be made with separate ajax)

![Search](https://github.com/jturgeon88/Soundify/blob/master/images/07-Search.jpg)

## Your Music
* `HeaderNavContainer` + `HeaderNav`
  * `NewPlaylistContainer`

* `PlaylistsIndexContainer` + `PlaylistsIndex`
  * Route: `/#/collection/playlists`
  * State: `playlists`
  * Components:
    * `PlaylistsIndexItem`
      * State: `playlists[:id]`

![playlists](https://github.com/jturgeon88/Soundify/blob/master/images/04-YourMusic%20-%20Playlists.jpg)

* `SongsIndexContainer` + `SongsIndex`
  * Route: `/#/collection/songs`
  * State: `songs`
  * Components:
    * `SongsIndexItem`
      * State: `songs[:id]`

![Songs](https://github.com/jturgeon88/Soundify/blob/master/images/06-YourMusic%20-%20Songs.jpg)

* `PlaylistShowContainer` + `PlaylistShow`
  * Route: `/#/collection/playlists/:playlistId`
  * State: `playlists[:id]`
  * Components: 
    * `SongsIndexItem`
    * State: `songs[:id]`
  
![PlaylistShow](https://github.com/jturgeon88/Soundify/blob/master/images/08-PlaylistShow.jpg)

* `NewPlaylistFormContainer` + `NewPlaylistForm`
  * Route: `/#/collection/playlists/new` and `/#/collection/playlists/:playlistId/edit`
  * State: `errors.newPlaylistForm`

![New Playlist](https://github.com/jturgeon88/Soundify/blob/master/images/09-NewPlaylistForm.jpg)
