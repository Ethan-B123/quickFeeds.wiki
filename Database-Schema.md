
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
user_id|integer|not null, foregin key, indexed
name|string|not null
* `user_id` references `users`

## feeds
column name|data type|details
---|---|---
id|integer|not null, primary key
url|string|not null, indexed, unique

## articles
column name|data type|details
---|---|---
id|integer|not null, primary key
title|string|not null
url|string|not null
description|text|not null
image|string|not null
publish_date|datetime|not null

## article_saves
column name|data type|details
---|---|---
id|integer|not null, primary key
user_id|integer|not null, foregin key, indexed
article_id|integer|not null, foregin key, indexed
* `user_id` references `users`
* `article_id` references `articles`

## collection_feeds
column name|data type|details
---|---|---
id|integer|not null, primary key
collection_id|integer|not null, foregin key, indexed
feed_id|integer|not null, foregin key, indexed
* `collection_id` references `collections`
* `feed_id` references `feeds`
