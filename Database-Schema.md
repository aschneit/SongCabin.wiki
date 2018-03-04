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
| band_location | string | |
| band_website | string | |
|created_at | datetime | not null |
|updated_at | datetime | not null | 


# albums 

| Column Name | Data Type | Details |
|-------------|-----------|---------|
|id| integer | not null, primary key|
|title| string | not null | 
| description | text | |
| image_url | string |  |
| user_id | integer | not null, indexed |
|created_at | datetime | not null |
|updated_at | datetime | not null | 

# tracks

| Column Name | Data Type | Details |
|-------------|-----------|---------|
|id| integer | not null, primary key|
|title| string | not null | 
| length | string | not null |
| sound_file | string | not null |
| album_id | integer | not null, indexed |
|created_at | datetime | not null |
|updated_at | datetime | not null | 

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
