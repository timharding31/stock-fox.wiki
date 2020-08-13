Frontend Routes
Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar` (changes based on login status, notable includes `AssetSearchComponent` if logged in)
    * (main component goes here)
    * `Footer`


The following routes, defined in App, will render components between NavBar and Footer.

* `/` (logged out)
  * `Splash`

* `/` (logged in)
  * `User Dashboard`
    * `WatchlistIndex`
    * `NewsFeedComponent`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/stocks/:stockSymbol`
  * `CollectionsComponent`
  * `StockPriceComponent`
  * `StockInformationComponent`
  * `StockChartComponent`
  * `StockNewsComponent`
  * `AddToWatchlist`

* `/crypto/:cryptoSymbol`
  * `CryptoPriceComponent`
  * `CryptoChartComponent`
  * `CryptoNewsComponent`
  * `AddToWatchlist`

* `/collections/:collectionId`
  * `CollectionComponent`

* `/users/:userId/watchlist`
  * `CollectionComponent` (Watchlist is a Collection)