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
    * `WatchlistShow`
      * `StockPriceSummary`
      * `CryptoPriceSummary`
    * `CollectionIndex`
    * `NewsFeedComponent`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/stocks/`
  * `StockIndex`

* `/stocks/:stockSymbol`
  * `StockCollectionsComponent`
  * `StockPriceDetail`
  * `StockInformationComponent`
  * `StockChartComponent`
  * `StockNewsComponent`
  * `AddToWatchlist`

* `/crypto/`
  * `CryptoIndex`

* `/crypto/:cryptoSymbol`
  * `CryptoPriceDetail`
  * `CryptoChartComponent`
  * `CryptoNewsComponent`
  * `AddToWatchlist`

* `/collections/`
  * `CollectionIndex`

* `/collections/:collectionId`
  * `CollectionShow`
  * `NewsFeedComponent`

* `/watchlist`
  * `CollectionComponent` (Watchlist is a special type of Collection)