* `Root` 
  * `App` 
    * `Modal` (the routes nested under `Modal` will be shown independently of each other)
      * `VideoUploadForm`
      * `Sidebar`
      * `UnsubcribeForm`
    * (The main component will go here) 

The following routes, defined in App, will render components within the `App`
* `/`
  * `VideosIndex`
    * `NavBar`
    * `SideBar`
    * `VideosIndexItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/videos/:videoId`
  * `VideoShow`
  * `NavBar`
    * `VideoCommentsList`
      * `VideoCommentsListItem`
    * `NextVideosList`
      * `NextVideosListItem`
* `/users/:userId`
  * `UserShow`
    * `NavBar`
    * `SideBar`
      * `SubscriptionsList`
        * `SubscriptionsListItem`
    * `UserInfoComponent`
    * `UserVideosIndex`
      * `UserVideosIndexItem`
    * `SubscriptionsIndex`
      * `SubscriptionsIndexItem`


