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

## session
* POST /api/session --log in
* DELETE /api/session --logout

## artists
* GET /api/artists/ --get all artists or filtered list
* GET /api/artists/:id --return one artist's info
* POST /api/artists/ --create an artist page 
* PATCH /api/artists/:id --edit artist's page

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





