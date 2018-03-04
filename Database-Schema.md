# users

| Column Name | Data Type | Details |
|-------------|-----------|---------|
|id| integer | not null, primary key|
|username| string | not null, indexed | 
|email | string | not null, indexed, unique|
|password_digest| string | not null | 
|session_token| string | not null, indexed, unique | 
|is_artist?| boolean | not null | 
| band_name | string | |
| band_description | text | |
| band_image_url | string | |
|created_at | datetime | not null |
|updated_at | datetime | not null | 




users: 

:id,
:username,
:password_digest,
:session_token

artists:

:id, 
:band_name,
:description,
:image_url,
:user_id 

albums:

:id,
:title,
:description,
:image_url,
:artist_id 

tracks:

:id,
:title,
:length,
:file,
:album_id

tags:

:id,
:name 

taggings:

:album_id, 
:tags_id 




***
