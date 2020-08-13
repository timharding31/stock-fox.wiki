# Backend Routes

## HTML
GET / StaticPagesController#root

## API Endpoints

### users
* `GET /api/users/:id` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up

### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### stocks
* `GET /api/stocks/:id` - returns stock information

### cryptos
* `GET /api/cryptos/:id` - return crypto information

### watches
* `GET /api/users/:user_id/watches` - returns user's watched assets
* `POST /api/users/:user_id/watches` - adds asset to watchlist
* `DELETE /api/users/:user_id/watches/:asset_type/:asset_id` - removes asset from watchlist (not sure if this is RESTful)

### collections
* `GET /api/collection` - returns all collection names
* `GET /api/collections/:collection_id` - returns collection information
