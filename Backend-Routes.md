# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints
`Users`

* `GET /api/users - returns all users`
* `POST /api/users - sign up users`

`Session`

* `GET /api/session - gets current user`
* `POST /api/session - log in`
* `DELETE /api/session - log out`

`Songs`

* `GET /api/songs - returns all songs`
* `GET /api/songs/:id - returns the song`

`Playlists`

* `GET /api/playlists - return the user's playlists`
* `GET /api/:playlists/:id - returns playlist show page`
* `NEW /api/:playlists/:new - opens a form for user to edit`
* `PATCH /api/playlists/:playlist_id - updates a playlist`
* `POST /api/playlists - creates a new playlist`
* `DELETE /api/playlists/:playlist_id - deletes playlist`

`Artists`

* `GET /api/artists - returns all artists`
* `GET /api/artists/:artist_id - return single artist`

`Albums`

* `GET /api/albums - return all albums`
* `GET /api/albums/:album_id - return single album`

`Likes`

* `POST /api/songs/:song_id/likes - like a song`
* `DELETE /api/songs/:song_id/likes - unlike a song`