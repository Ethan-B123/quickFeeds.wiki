
## users
column name|data type|details
---|---|---
id|integer|not null, primary key
username|string|not null, indexed, unique
password_digest|string|not null
session_token|string|not null, indexed, unique
created_at|datetime|not null
updated_at|datetime|not null

## collections
column name|data type|details
---|---|---
id|integer|not null, primary key
name|string|not null


## feeds
column name|data type|details
---|---|---
id|integer|not null, primary key
url|string|not null, indexed, unique
description|string|not null
title|string|not null
image_url|string|

## articles
column name|data type|details
---|---|---
id|integer|not null, primary key
title|string|not null
url|string|not null, indexed, unique
description|text|not null
image|string|not null
publish_date|datetime|not null
feed_id|integer|not null, indexed
* `feed_id` references `feed`

## article_saves
column name|data type|details
---|---|---
id|integer|not null, primary key
user_id|integer|not null, foregin key, indexed
article_id|integer|not null, foregin key, indexed
* `user_id` references `users`
* `article_id` references `articles`
* index on `[:article_id, :user_id], unique: true`

## collection_feeds
column name|data type|details
---|---|---
id|integer|not null, primary key
collection_id|integer|not null, foregin key, indexed
feed_id|integer|not null, foregin key, indexed
* `collection_id` references `collections`
* `feed_id` references `feeds`
* index on `[:collection_id, :feed_id], unique: true`

## collection_membership
column name|data type|details
---|---|---
id|integer|not null, primary key
user_id|integer|not null, foregin key, indexed
collection_id|integer|not null, foregin key, indexed
* `user_id` references `users`
* `collection_id` references `collections`
* index on `[:collection_id, :feed_id], unique: true`
