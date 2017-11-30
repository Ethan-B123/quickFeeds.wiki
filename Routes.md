# Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

## Users
* `GET /api/users/:id` - returns user profile
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - update profile

## Session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## Feeds
* `POST /api/feeds` - create new feed
* `GET /api/feeds/` - returns feeds
* `GET /api/feeds/:id` - returns articles in feed

## Reads
* `POST /api/reads` - create new read
* `GET /api/reads/` - returns reads
* `GET /api/reads/:id` - returns articles in read

## Articles
* `GET /api/articles` - returns relevant articles (filtered by data/params)
* `GET /api/articles/:id` - returns article

## Collections
* `GET /api/collections` - return all collections belonging to current_user
* `POST /api/collections` - create new collection
* `PATCH /api/collections/:id` - edit a collection
* `GET /api/collections/:id` - return a collection
* `DELETE /api/collections/:id` - destroy a collection

## Collection_feeds
* `POST /api/collections/:collection_id/collection_feeds` - create new collection_feed
* `DELETE /api/collection_feeds/:id` - destroy a collection_feed

## Frontend Routes
* `/login`
* `/signup`
* `/addFeed` - new feed form
* `/feeds` - show all feeds
* `/reads` - show all saved reads
* `/feed/:feedId` - show all articles from selected feed
* `/read/:readId` - show all articles from selected feed
* `/Collection/:collectionId` - show all articles from selected collection