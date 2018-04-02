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
### `progresses`
* `POST /api/progresses` -store the progress
* `GET /api/progress/:id` -retrieve a progress 
### `answers`
* `POST /api/answers` -save the answer
* `GET /api/answer/:id` -retrieve a answer
