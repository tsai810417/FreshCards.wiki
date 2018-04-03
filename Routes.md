# **FreshCards Routes**           
## Frontend Routes         
* `/login`
* `/signup`
* `/land` -landing page
* `/users/:userId` -user profile
* `/decks/new` -create a new deck
* `/decks/deckId` -study a deck
* `/decks/deckId/edit` -update a deck          
## API Endpoints       
### `users`
* `POST /api/users` -sign up      
### `decks`
* `GET /api/decks` -get all the decks might filtered by desire subject
* `GET /api/deck/:id` -return a deck
* `POST /api/decks` -create new deck
* `PATCH /api/deck/:id` -update a deck
* `POST /api/deck/:id/questions` -save the question
* `POST /api/deck/:id/answers` -save the answer
### `progresses`
* `POST /api/progresses` -store the progress
* `GET /api/progress/:id` -retrieve a progress 
### `answers`
* `PATCH /api/answer/:id` -update a answer 
* `GET /api/answer/:id` -retrieve a answer
### `questions`
* `PATCH /api/question/:id` -update a question 
* `GET /api/question/:id` -retrieve a question