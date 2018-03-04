# Frontend: 

* /login
* /search (query string)
* /artists/:artistId
* /artists/:artistId/albums/:albumId
* /artists/:artistId/upload_track
* /artists/:artistId/new
* /artists/:artistId/edit_profile
* /artists/:artistId/albums/:albumId/tracks/:trackId


# Backend:

## users
* POST /api/users --sign up
* GET /api/users/ --get all users (artists) or filtered list
* GET /api/users/:id --return one user's (artist's) info
* PATCH /api/users/:id --edit user's (artist's) info

## session
* POST /api/session --log in
* DELETE /api/session --logout

## albums 

* GET /api/albums/ --get all albums (filtered by artist, etc.)
* GET /api/albums/:id --return one album's info (along with tracks)
* (POST /api/albums/ --create an album) 
* (PATCH /api/albums/:id --edit album)
* (DELETE /api/albums/:id --delete album)

## tracks 

* GET /api/tracks/:id  --get a single track
* POST /api/tracks/ --create a track
* (DELETE /api/tracks/:id --delete track)





