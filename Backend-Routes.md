# Backend Routes

## HTML
GET / StaticPagesController#root

## API Endpoints

### users
* `POST /api/users` - sign up

### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### stocks
* `GET /api/stocks` - returns all stocks' information
* `GET /api/stocks/:symbol` - returns single stock's information
* `POST /api/stocks/:stock_symbol/watchlist` - adds stock to current user's watchlist
* `DELETE /api/stocks/:stock_symbol/watchlist` - removes stock from current user's watchlist
* `PATCH /api/stocks/:symbol` - updates a stock's price in DB (once per day)

### cryptos
* `GET /api/cryptos` - returns all cryptos' information
* `GET /api/cryptos/:symbol` - returns single crypto asset's information
* `POST /api/cryptos/:crypto_symbol/watchlist` - adds crypto to current user's watchlist
* `DELETE /api/cryptos/:crypto_symbol/watchlist` - removes crypto from current user's watchlist
* `PATCH /api/cryptos/:symbol` - updates a crypto asset's price in DB (once per day)

### watchlist
* `GET /api/watchlist` - returns current user's watched assets

### collections
* `GET /api/collections` - returns all collection names
* `GET /api/collections/:collection_id` - returns collection information
