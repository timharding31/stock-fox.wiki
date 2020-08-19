```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "timharding_"
      }
    },
    watchList: {
      stocks: ['AAPL', 'GOOG'],
      crypto: ['BTC'],
    },
    stocks: {
      'GOOG': {
        id: 21,
        symbol: "GOOG",
        price: 254.81
      },
      'AAPL': {
        id: 22,
        symbol: "AAPL",
        price: 302.30
      }
    }
    crypto: {
      'BTC': {
        id: 31,
        symbol: "BTC",
        price: 1204.55
      }
    },
    news: [
      {
        "category": "company news",
        "datetime": 1569528720,
        "headline": "HEADLINE_TEXT",
        "id": 25287,
        "image": "IMAGE_URL",
        "related": "AAPL",
        "source": "SOURCE_TEXT",
        "summary": "SUMMARY_TEXT",
        "url": "ARTICLE_URL"
      }, ...
    ]
  },
  ui: {
    loading: true / false,
    displayMode: light / dark
  },
  errors: {
    login: ["Incorrect username and/or password"],
    watchlist: ["No results"],
    asset: ["Trouble fetching stock information"]
  },
  session: { currentUserId: 1 }
}
```