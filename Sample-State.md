`{
  entities: {
    users: {
      1: {
        id: 1,
        username: "timharding_"
      }
    },
    watch_lists: {
      11: {
        id: 11,
        user_id: 1,
        asset_id: 21
      }
    },
    watched_assets: {
      21: {
        id: 21,
        ticker: "GOOG"
      },
      22: {
        id: 22,
        ticker: "AAPL"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username and/or password"],
    assetSearch: ["No results"]
  },
  session: { currentUserId: 1 }
}`