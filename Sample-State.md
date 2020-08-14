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
      11: {
        id: 11,
        asset_type: stock,
        asset_id: 21
      },
      12: {
        id: 12,
        asset_type: crypto,
        asset_id: 31
      }
    },
    stocks: {
      21: {
        id: 21,
        symbol: "GOOG",
        price: 254.81
      },
      22: {
        id: 22,
        symbol: "AAPL",
        price: 302.30
      }
    }
    crypto: {
      31: {
        id: 31,
        symbol: "BTC",
        price: 1204.55
      }
    }
  },
  ui: {
    loading: true / false,
    displayMode: light / dark
  },
  errors: {
    login: ["Incorrect username and/or password"],
    assetSearch: ["No results"]
  },
  session: { currentUserId: 1 }
}
```