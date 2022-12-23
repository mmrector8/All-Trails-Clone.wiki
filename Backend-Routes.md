## Users
 * POST `/api/users` - sign up page
 * GET `/api/users/:id` -shows specific user's page
 * PATCH `/api/users/:id`, edit a user's information
 
## Session
* GET `/api/session`
* POST `/api/session`: Login
* DELETE `/api/session`: Logout

## Hikes
* GET `/api/hikes` - returns all relevant trails and reviews, filtered by params
* GET `/api/hikes/:id` - returns information about a given hike

## Parks
* GET `/api/parks/` - returns list of relevant parks
* GET `/api/parks/:id` - returns show page of park with links to associated hikes

## Reviews
 * POST `/hikes/:id/reviews` - post a new review
 * PATCH `/hikes/:id/reviews/:review_id/edit` - edit your own review
 * DELETE `/hikes/reviews` - delete your own review