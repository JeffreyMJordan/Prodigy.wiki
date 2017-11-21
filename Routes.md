# Routes
## Frontend Routes 
* /login
* /signup
* /songs/:id
* /songs/:song_id/:referent_id 
* /songs
* /songs/new 
* /artists/:id
* /artists/:artistId/albums
* /artists/:artistId/:albumId

## API Endpoints 
* GET `/api/referents/:id`
* POST `/api/referents`
* DELETE `/api/referents`
* POST `/api/session`
* DELETE `/api/session`
* POST `/api/songs`
* PATCH `/api/songs/:song_id`
* DELETE `/api/songs/:song_id`
* CREATE `/api/:songId/referents`
* DELETE `/api/:songId//referents/:referent_id`
* CREATE `/api/:songId/referents/:referent_id/annotations` 
* PATCH `/api/:songId/referents/:referent_id/annotations/:annotation_id`
* DELETE `/api/:songId/referents/:referent_id/annotations/:annotation_id`
* CREATE `/api/:songId/referents/:referent_id/annotations/:annotation_id/comments`
* DELETE `/api/:songId/referents/:referent_id/annotations/:annotation_id/comments/:comment_id`
