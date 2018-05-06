# Database Schema

## `users`

| column name   | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| username  | string  | not null, indexed, unique |
| password_digest |	  string |	  not null |
| session_token	 | string	|  not null, indexed, unique|

* index on username, unique: true
* index on session_token, unique: true

## `playlists`

| column name   | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| title |  string |	  not null |
|  author_id|	  integer|	  not null, foreign key, indexed |

* `author_id` references `users`
* index on `author_id`

## `songs`

| column name   | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| title|	  string|	  not null|
|  artist_id|	  integer|	  not null, foreign key, indexed|

* `artist_id` references `artists`
* index on `artist_id`
   	 	 
## `playlist_adds`

| column name   | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| playlist_id|	  integer|	  not null, foreign key, indexed|
|  song_id|	  integer|	  not null, foreign key, indexed|

* `playlist_id` references `playlists`
* `song_id` references `songs`
* index on `:playlist_id, unique: true`
* index on `:song_id, unique: true`

## `artists`
| column name   | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
|  name	  |string|	not null|

## `genres`
| column name   | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
 | title|	  string|	  not null|

## `genre_connections`

| column name   | data type | details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
|  playlist_id|	  integer|	  not null, foreign key, indexed|
|  genre_id|	  integer|	  not null, foreign key (references genres), indexed|

* `playlist_id` references `playlists`
* `genre_id` references `genres`
* index on `:playlist_id, unique: true`
* index on `:genre_id, unique: true`