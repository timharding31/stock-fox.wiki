# Postgres Database Schema

### `users`
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`email`|string|not null, indexed, unique|
|`username`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|

* index on `username, unique: true`
* index on `email, unique: true`
  * (users will be able to sign-in using username or email, both are required for sign-up)
* index on `session_token, unique: true`


### `stocks`
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`name`|string|not null|
|`symbol`|string|not null, indexed, unique|
|`price`|integer|not null|
|`exchange`|string||
|`marketcap`|string||
|`ipoyear`|integer||
|`sector`|string|
|`industry`|string||

* index on `symbol, unique: true`
  * (`price` & `marketcap` are saved to DB once/day. Real-time price default in application is handled via API call)
* `price` is stored as integer (price in _cents_)

### `cryptos`
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`name`|string|not null|
|`symbol`|string|not null, indexed, unique|
|`price`|float|not null|

* index on `symbol, unique: true`
  * (`price` is saved to DB once/day. Real-time price information in application is handled via API call)
* `price` is stored as integer (price in _cents_)

### `watches`
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`watchable_id`|integer|not null, indexed, foreign key|
|`watchable_type`|string|not null, indexed|

* `user_id` references `users` table
* index on `user_id`
* `watchable_id` references `stocks` or `cryptos` table (determined by polymorphic `watchable_type`)
* index on `[watchable_type, watchable_id]`
* `validates asset_id, uniqueness: { scope: [:asset_type, :user_id] }`

### `portfolios` (bonus functionality)
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`asset_id`|integer|not null, indexed, foreign key|
|`asset_type`|string|not null, indexed|
|`amt`|integer|not null|

* `user_id` references `users` table
* index on `user_id`
* `asset_id` references `stocks` or `cryptos` table (determined by polymorphic asset_type)
* index on `asset_id`
* index on `[asset_type, asset_id]`
* `validates asset_id, uniqueness: { scope: [:asset_type, :user_id] }`

### `collections`
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`name`|string|not null, indexed, unique|

### `collection_tags`
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`collection_id`|integer|not null, indexed, foreign key|
|`stock_id`|integer|not null, indexed, foreign key|

* `collection_id` references `collections` table
* index on `collection_id`
* `stock_id` references `stocks` table
* index on `collection_id`
