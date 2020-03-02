# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### users
* `GET /api/users/:userId` - returns the user information of displayed decks
* `POST /api/users` - sign up

### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### decks
* `GET /api/decks` - returns relevant decks (filtered by `data / params`)
* `GET /api/decks/:id` - returns a deck
* `POST /api/decks` - creates a deck
* `PATCH /api/decks/:id` - edit a deck
* `DELETE /api/decks/:id` - remove a deck

### cards
* `GET /api/decks/:deck_id/cards` returns a deck's cards
* `GET /api/decks/:deck_id/cards/:id` returns a card
* `POST /api/decks/:deck_id/cards` create a card in a deck
* `PATCH /api/decks/:deck_id/cards/:id` edit a card in a deck
* `DELETE /api/decks/:deck_id/cards/:id` remove a card from a deck

### subjects
* `GET /api/subjects` returns all subjects
* `GET /api/subjects/:id` returns a list of decks associated with a subject