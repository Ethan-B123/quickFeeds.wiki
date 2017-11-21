# React Component Hierarchy

## Functional Component Hierarchy

* `Root`
  * `App`
    * `NavBar`
    * `Signup`
    * `Login`
    * `MainContent`

## SignUp
  * Route: `/signup`
  * Components: `SessionFormContainer` + `SessionForm`
    * State: `session`

## Login
  * Route: `/login`
  * Components: `SessionFormContainer` + `SessionForm`
    * State: `session`


## SideNav
  * Route: `/`
  * Redirects to: `/feeds`
  * Components: 
    * `AddFeedButton`
    * `UserCollectionIndexContainer` + `UserCollectionIndex`
      * State: `collections`, `feeds`
      * Components: `UserCollectionIndexItem`


## TopNav
  * Route: `/`
    * Components:
      * `SearchBarContainer` + `SearchBar`
        * State: `feeds`, `articles`, `reads`
      * `SessionButtonsContainer` + `SessionButtons`

## AddFeedForm
  * Route: `/addFeed`
  * Components: `AddFeedFormContainer` + `AddFeedForm`
    * State: `feeds`

## FeedIndex
  * Route: `/feeds`
  * Components:
    * `FeedIndexContainer` + `FeedIndex`
    * `FeedIndexItem`
      * State: `feeds`

## FeedShow
  * Route: `/feed/:feedId`
  * Components: `FeedShowContainer` + `FeedShow` + `ArticleIndexItem`
    * State: `feeds`, `articles`

## CollectionShow
  * Route: `/Collection/:collectionId`
  * Components: `CollectionShowContainer` + `CollectionShow` + `ArticleIndexItem`
    * State: `collections[:id]`, `feeds`, `articles`