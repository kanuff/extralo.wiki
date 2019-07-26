# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
###  `users`
* `GET api/users` ------> `UsersController#index` - return user emails and id for user search/adding to cards
* `GET api/user/:id` --> `UsersController#show` - return a single user's email/username
* `GET api/users` ------> `UsersController#create` - sign-up a new user

###  `session`
* `POST /api/session` ----> `SessionsController#create` - allow user to login
* `DELETE /api/session` --> `SessionsController#destroy` - allow user to logout

###  `boards`
* `GET /api/boards` ---> `BoardsController#index` - returns the name and id of all boards that the `current_user` belongs to
* `GET /api/board/:id` --> `BoardsController#show` - returns detailed information about a specific board that the `current_user` belongs to, including `Lists` and `Cards` that belong to that board
