# Postgres Database Schema

### `users`
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`email`|string|not null, indexed, unique|
|`username`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|


### `stocks`
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`ticker`|string|not null, indexed, unique|

### `cryptos`
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`symbol`|string|not null, indexed, unique|

### `watch_lists`
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|

### `portfolios` (Bonus?)
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|

### `asset_lists`
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`list_id`|integer|not null, indexed, foreign key|
|`list_type`|string|not null, indexed|
|`asset_id`|integer|not null, indexed, foreign key|
|`asset_type`|string|not null, indexed|
|`amt`|integer|(only if implementing portfolios)|

### `tags`
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`name`|string|not null, indexed, unique|

### `taggings`
|col_name|data_type|details|
|--------|---------|-------|
|`id`|integer|not null, primary key|
|`tag_id`|integer|not null, indexed, foreign key|
|`asset_id`|integer|not null, indexed, foreign key|
