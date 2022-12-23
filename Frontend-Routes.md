### Visible always
 * `/`
   * `SplashPage`
* `hikes/hike_name?search=true`
   * `HikesIndex`
* `hikes/:id`
   * `HikeShow`
     * `HikeIndexItem`
     * `HikeReviewsIndex`
* `parks/park_name?search=true`
  * `ParksIndex`

### Visible when logged in

* `users/:userId`
  * `ProfileComponent`

* `hikes/:id/reviews/new`
  * `HikeReviewForm`
* `hikes/:id/reviews/:id/:new`
  * `EditReviewForm`

### Visible when logged out
* `/login`
  * `NewSessionForm`
* `/signup`
  * `NewUserForm`


