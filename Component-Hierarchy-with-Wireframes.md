# React Component Hierarchy with Wireframes      
## Functional Component Hierarchy     
+ `Root`
    + `App`
        + `NavBar`
        + `Main`
        + `Footer`     
## NavBar      
+ `NavBar`
    + Components
        + `DropdownContainer` + `Dropdown` 
           + State: `subjects`
        + `SessionButtonsContainer` + `SessionButtons`
           + State: `session`
![LandingPage](https://github.com/tsai810417/resources/blob/master/lading_page.png?raw=true)            
## Decks             
* `DeckIndexContainer` + `DeckIndex`
   * Route: `/#/dashboard`
   * State: `decks`
   * Components:
      * `DeckIndexItem`
          * State: `decks[:id]`
* `ProfileDeckIndexContainer` + `DeckIndex`
   * Routes: `/#/profile`
   * State: `decks`, `users`
   * Components:
      * `DeckIndexItem`
          * State: `deck[:id]`, `user[:id]`
![UserProfile](https://github.com/tsai810417/resources/blob/master/UserProfile.png?raw=true)
* `DeckShowContainer` + `DeckShow`
   * Route: `/#/decks/:deckId`
   * State: `deck[:id]`, `questions[:id]`, `answers[:id]`
![DeckShow](https://github.com/tsai810417/resources/blob/master/DeckShow.png?raw=true)
* `DeckFormContainer` + `DeckForm`
   * Route: `/#/decks/new` or `/#/decks/:deckId/edit`
   * State: `errors.deckForm`
![DeckForm](https://github.com/tsai810417/resources/blob/master/DeckForm1.png?raw=true)
## Session       
* `SessionFormContainer` + `SessionForm`
   * Route: `/#/login` or `/#/signup`
   * State: `errors.login`, `errors.signup`    
![LogInPage](https://github.com/tsai810417/resources/blob/master/LogInPage.png?raw=true)
## DecksSearch        
* `DeckSearchIndexContainer` + `UserSearchIndex`
   * Route: `/#/profile`
   * State: `ui`
   * Components: 
       * `UserSearchIndexItem`
       * State: none

![DeckSearch](https://github.com/tsai810417/resources/blob/master/SearchDeck.png?raw=true)


