# Schema Information      
## users     
| Column Name | Data Type | Details |
|----------------|-----------|--------------------------|
| id | integer | not null, primary key |
| username |   string  | not null, indexed, unique |
| email | string | not null, unique |
| session_token | string |not null|
| password_diget | string | not null |           
## decks
| Column Name | Data Type | Details |
|----------------|-----------|--------------------------|
| id | integer | not null, primary key |
| deck_name | string | not null|
| author_id | integer | not null, foreign key |
| subject_id | integer | not null, foreign key |
* #### author_id: references Users
* #### subject_id: references Subjects                 
## subjects
| Column Name | Data Type | Details |
|----------------|-----------|--------------------------|
| id | integer | not null, primary key |
| title | string | not null, unique |         
## questions
| Column Name | Data Type | Details |
|----------------|-----------|--------------------------|
| id | integer | not null, primary key |
| deck_id | integer | not null, foreign key |
| answer_id | integer | not null, foreign key |
| body | text | not null, indexed, unique |
* #### deck_id: references Decks     
* #### answer_id: references Answers               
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
| deck_id | integer | not null, foreign key |
| user_id | integer | not null, foreign key |          
* #### deck_id: references to Decks
* #### user_id: references to Users


