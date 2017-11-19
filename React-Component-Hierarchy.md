# React Component Hierarchy

## Functional Component Hierarchy

* `Root`
  * `App`
    * `NavBar`
    * `Signup`
    * `Login`
    * `MainContent`

## NavBar
  * Route: `/`
  * Components: `SessionButtonsContainer` + `SessionButtons`
    * State: `session`

## SignUp
  * Route: `/signup`
  * Components: `SessionFormContainer` + `SessionForm`
    * State: `session`

## Login
  * Route: `/login`
  * Components: `SessionFormContainer` + `SessionForm`
    * State: `session`


**Note:** All other components are rendered inside of `MainContent`

## SideNav
  * Route: `/main`
  * Components: `UserCollectionIndexContainer` + `UserCollectionIndex`
    * State: `users`, `collections`, `feeds`

## AddContentForm
  * Route: `/main/addContent`
  * Components: `AddContentFormContainer` + `AddContentForm`

## FeedIndex
  * Route: `/main/feeds`
  * Components: `FeedIndexContainer` + `FeedIndex` + `FeedIndexItem`
    * State: `feeds`

## FeedShow
  * Route: `/main/feed/:feedId`
  * Components: `FeedShowContainer` + `FeedShowShow` + `ArticleIndexItem`
    * State: `feeds`, `articles`

## CollectionShow
  * Route: `/main/Collection/:collectionId`
  * Components: `CollectionShowContainer` + `CollectionShow` + `ArticleIndexItem`
    * State: `collections[:id]`, `feeds`, `articles`