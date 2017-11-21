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

## Articles
* `GET /api/articles` - returns relevant articles (filtered by data/params)
* `GET /api/articles/:id` - returns article

## Collections
* `POST /api/collections` - create new collection
* `PATCH /api/collections` - edit a collection
* `GET /api/collections/:id` - return a collection

## Frontend Routes
* `/login`
* `/signup`
* `/main`
* `/main/addContent` - new feed form
* `/main/feeds` - show all feeds
* `/main/feed/:feedId` - show all articles from selected feed
* `/main/Collection/:collectionId` - show all articles from selected collection