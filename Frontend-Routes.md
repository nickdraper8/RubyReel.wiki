# Frontend Routes
* `Root` 
  * `App` 
    * (The main component will go here) 

The following routes, defined in App, will render components within the `App`
* `/`
  * `NavBar`
  * `SideBar`
  * `VideosIndex`
    * `VideosIndexItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/videos/:videoId`
  * `NavBar`
  * `SideBar`
  * `VideoShow`
    * `VideoComponent`
      * `VideoCommentsList`
      * `VideoCommentsListItem`
    * `NextVideosList`
      * `NextVideosListItem`
* `/users/:userId`
  * `NavBar`
  * `SideBar`
  * `UserShow`
    * `UserInfoComponent`
    * `UserVideosIndex`
      * `UserVideosIndexItem`
    * `SubscriptionsList`
      * `SubscriptionsListItem`
* `/uploadvideo`
  * `VideoForm`


