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

### `MusicBar`
* `MusicBar`
  * Components:
    * `NowPlayingContainer` + `NowPlaying`
    * `PlayBarContainer` + `PlayBar`

**NOTE**: The following components are rendered inside `MainPage`

## Home
* `HeaderNavContainer` + `HeaderNav`
  * `NewPlaylistContainer`

* `FeaturedIndexContainer` + `FeaturedIndex`
  * Route: 
  * State: 
  * Components:
    * `FeaturedIndexItem`
      * State: `playlists`, `artists`
    * `FeaturedCategoryRow`
      * State: 

![Featured](https://github.com/jturgeon88/Soundify/blob/master/images/01-Home%20-%20Featured.jpg)

* `GenresIndexContainer`


    
