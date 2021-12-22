# RDB
## DB Diagram
![DB Diagram](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/50b8dfb8-49f3-4b8b-87ff-6fb3a1cd5ece/NetflixSchool_DB_Schema.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211222T003724Z&X-Amz-Expires=86400&X-Amz-Signature=c2080a7c31f1b711de1bede39977ff93353796b8a009416a644f9cf9a144b5f7&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22NetflixSchool_DB_Schema.png%22&x-id=GetObject)

## Models
### netflix_contents
- id (PK) - int
- netflix_id - int
- type (FK) - int  ⇒  content_types.id
- title - string
- title_en - string
- title_kr - string
- genre - string
- age_rating - string
- director - string
- release_year - int
- running_time - string
- stroy - text
- subs_path - string
- IMG_PATH - string
- word_difficulty_level - int
- words_per_second - float
- content_level - int

### content_types
- id (PK) - int
- name - string

### content_unique_words
- id (PK) - int
- content_id (FK) - int  ⇒ netfilx_contents.id
- word - string
- level - int
- frequency - int
- hashtage - string

### sentences
- id (PK) - int
- content_id (FK) - int  ⇒ netfilx_contents.id
- start - string
- sentence - string
- word - string
- level - int

### content_hashtags
- id (PK) - int
- content_id (FK) - int  ⇒ netfilx_contents.id
- hashtag - string

### content_word_levels
- id (PK) - int
- content_id (FK) - int  ⇒ netfilx_contents.id
- level_1 - int
- level_2 - int
- level_3 - int
- level_4 - int
- level_5 - int
- level_6 - int
- WPS - float

### test_questions
- id (PK) - int
- question - string
- korean - string
- file_path - string
- type - int
- level - string
- choice1 - string
- choice2 - string
- choice3 - string
- choice4 - string
- choice5 - string
- answer - int