# Routes
## HTML
## API Endpoints

### `users`
* `POST /api/users` - signup

### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `playlists`
*  `GET /api/playlists` - returns relevant playlists (filtered by data/params)
*  `GET /api/playlists/:id` - returns playlist
*  `POST /api/playlists` - creates a playlist
*  `PATCH /api/playlists/:id` - edit a playlist
*  `DELETE /api/playlists/:id` - delete a playlist

### `songs`
* `GET /api/songs` - returns relevant songs (filtered by data/params)
* `GET /api/songs/:id` - returns song

### `genres`
* `GET /api/genres` - returns relevant genres (filtered by data/params)
* `GET /api/genres/:id` - returns genre

### `artists`
* `GET /api/artists` - returns relevant artists (filtered by data/params)
* `GET /api/artists/:id` - returns artist

### `playlist_adds`
* `POST /api/playlists/:playlistId/adds`
* `DELETE /api/playlists/:playlistId/adds`

## Frontend Routes

* `/` - splash page
* `/login`
* `/signup`
* `/featured` - home page
* `/playlists` - playlists index page
* `/playlists/new` - create a playlist
* `/playlists/:playlistId` - playlist show page
* `/playlist/:playlistId/edit` - update a playlist
* `/songs` - songs index page
* `/genres` - genres index page
* `/genres/:genreId` - genre show page
* `/artists` - artists index page
* `/artists/genreId` - artist show page
* `/search` - search form
* `/search/results` - search results index page