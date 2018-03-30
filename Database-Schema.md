# Schema Information      
## users     
| Column Name | Data Type | Details |
|----------------|-----------|--------------------------|
| id | integer | not null, primary key |
| username |   string  | not null, indexed, unique |
| session_token | string |not null|
| password_diget | string | not null |           
## decks
| Column Name | Data Type | Details |
|----------------|-----------|--------------------------|
| id | integer | not null, primary key |
| deck_name | string | not null|
| author_id | integer | not null, foreign key(references to users), indexed, unique |
| subject_id | integer | not null, foreign key(references to subjects), indexed, unique |       
## subjects
| Column Name | Data Type | Details |
|----------------|-----------|--------------------------|
| id | integer | not null, primary key |
| title | string | not null, unique |         
## questions
| Column Name | Data Type | Details |
|----------------|-----------|--------------------------|
| id | integer | not null, primary key |
| deck_id | integer | not null, foreign key(references to decks), indexed, unique |
| answer_id | integer | not null, foreign key(references to decks), indexed, unique |
| body | text | not null, indexed, unique |     
## answers
| Column Name | Data Type | Details |
|----------------|-----------|--------------------------|
| id | integer | not null, primary key |
| body | text | not null, indexed, unique |
## progresses
| Column Name | Data Type | Details |
|----------------|-----------|--------------------------|
| id | integer | not null, primary key |
| status | integer | not null |
| deck_id | integer | not null, foreign key(references to decks), indexed, unique |
| user_id | integer | not null, foreign key(references to users), indexed, unique |


