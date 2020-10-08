# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns a user's information for User Search feature 
* `GET /api/users/:id/classes` - returns information about classes that a user has signed up for
    * Used for profile/dashboard features 
* `GET /api/users/:id/user_follows` - returns all users that a user is following 
* `GET /api/users/:id/user_followers` - returns all users that follow a user 
* `POST /api/users` - sign up user 


