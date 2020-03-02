## Frontend Routes

Our components are organized thusly:
* `Root`
    * `App`
        * `NavBar`
        * (main component)
        * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
    * `Splash page`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/users/:userId`
    * `ProfilePage`
    * `DeckIndex`
        * `DeckIndexItem`
* `/decks/new`
    * `NewDeckForm`
* `/decks/:deckId/show`
    * `DeckShow`
    * `CardIndex`
        * `CardIndexItem`
* `/decks/:deckId/edit`
    * `EditDeckForm`
* `/cards/new`
    * `NewCardForm`
* `/cards/:cardId/show`
    * `CardShow`
* `/cards/:cardId/edit`
    * `EditCardForm`
* `/subjects`
    * `SubjectsIndex`
* `/subjects/:id`
    * `SubjectsShow`