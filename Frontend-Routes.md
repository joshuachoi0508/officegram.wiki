## Frontend Routs
Components:

* Root
  * App
     * NavBar
     * Main components (profile, feed, user pages, etc)
     * Footer

Main components: 

* `/signup`
  * UserForm
* `/login`
  * UserForm
* `/` - root page if logged in (redirects to signup or login if logged out)
  * PhotoIndex
    * PhotoIndexItem
* `/users/:userId` - user profile
  * ProfileComponent
  * UserPhotoIndex
      * UserPhotoIndexItem
* `/posts/new` - post create page
  * PhotoForm
* `/posts/:postId` - post show page
  * PhotoShow
* `/posts/:postId/edit` - post edit page
  * PhotoForm

