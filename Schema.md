# Schema
## `users` 
| Column name   | data type     |details|
| ------------- |:-------------| :-----|
| id            | integer       | not null, primary key|
| username      | string      |   not null, indexed, unique |
| password_digest | string      |    not null, indexed, unique |
|session_token | integer | not null|
|img_url|string||
|created_at|datetime|not null|
|updated_at|datetime|not null|

## `songs`
| Column name   | data type     |details|
| ------------- |:-------------| :-----|
|id |integer| not null, primary key |
|title| string|not null, indexed |
|artist_id|integer| foreign key|
|album_id |integer|foreign key |
|creator_id| integer| not null, foreign key| 
|lyrics| text | not null| 

## `artists`
| Column name   | data type     |details|
| ------------- |:-------------| :-----|
|id |integer| not null, primary key
| name| string |not null, indexed| 
|image_url| string| |
|description| text| |

## `albums`
| Column name   | data type     |details|
| ------------- |:-------------| :-----|
|id| integer| not null, primary key|
|title| string| not null| 
|artist_id| integer| not null, foreign key| 
|image_url| string| | 
|description| text| |

## `referents`
| Column name   | data type     |details|
| ------------- |:-------------| :-----|
|id| integer| not null, primary key|
| fragment| string|not null, indexed |
|start_idx| integer|not null, foreign_key|
|end_idx| integer| not null, foreign_key|
|creator_id| integer|not null, foreign key |
|song_id|integer| not null, foreign key| 

## `annotations`
| Column name   | data type     |details|
| ------------- |:-------------| :-----|
|id| integer| not null, primary key| 
|referent_id|integer|not null, foreign key| 
|author_id| integer| not null, foreign key|
|body|text||

## `comments`
| Column name   | data type     |details|
| ------------- |:-------------| :-----|
| id| integer| not null, primary key| 
| annotation_id| integer| not null, foreign key| 
|author_id| integer| not null, foreign key|
|body|text||

## `upvotes`
| Column name   | data type     |details|
| ------------- |:-------------| :-----|
|id|integer|not null, primary key| 
|annotation_id|integer|not null, foreign key|
|user_id|integer|integer|not null, foreign key|