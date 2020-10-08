# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns a user's information for User Search feature 
* `GET /api/users/:user_id/classes` - returns information about classes that a user has signed up for
* `GET /api/users/:user_id/user_follows` - returns all users that a user is following 
* `GET /api/users/:user_id/user_challenges` - returns all challenges of a user 
* `POST /api/users` - sign up user 
* `POST /api/users/:user_id/classes/:id` - follow a class 
* `POST /api/users/:user_id/user_follows/:id` - follow a user 
* `POST /api/users/:user_id/challenges/:id` - follow a challenge
* `DELETE /api/users/:user_id/classes/:id` - unfollow a class 
* `DELETE /api/users/:user_id/user_follows/:id` - unfollow a user 
* `DELETE /api/users/:user_id/user_challenges/:id` - unfollow a challenge

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out 

### `classes`
* `GET /api/classes` - returns information about all classes 
* `GET /api/classes/:id` - returns information about a class 
* `GET /api/classes/:category` - returns information about all classes of a category 

### `challenges`
* `GET /api/challenges` - returns info about all challenges
* `GET /api/challenges/:id` - returns information about a single challenge