# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
###  `users`
* `GET api/users` ------> `UsersController#index` - return user emails and id for user search/adding to cards
* `GET api/user/:id` --> `UsersController#show` - return a single user's email/username
* `POST api/users` -----> `UsersController#create` - sign-up a new user

###  `session`
* `POST /api/session` ----> `SessionsController#create` - allow user to login
* `DELETE /api/session` --> `SessionsController#destroy` - allow user to logout

###  `boards`
* `GET /api/boards` --------> `BoardsController#index` - returns the name and id of all boards that the `current_user` belongs to
* `GET /api/board/:id` -----> `BoardsController#show` - returns detailed information about a specific board that the `current_user` belongs to, including `Lists` and `Cards` that belong to that board
* `POST /api/boards` -------> `BoardsController#create` - create a new `Board` belonging to the `current_user`
* `DELETE /api/board/:id` --> `BoardsController#destroy` - delete a `Board` for which the `current_user` has admin permissions
* `PATCH /api/board/:id` ---> `BoardsController#update` - update a `Board` belonging to the `current_user`

###  `lists`
* `POST /api/lists` --------> `ListsController#create` - create a `List`
* `PATCH /api/list/:id` ----> `ListsController#update` - update a `List`
* `DELETE /api/list/:id` ---> `ListsController#destroy` - destroy a `List`

###  `cards`
* `GET /api/card/:id` ------> `CardsController#show` - fetch detailed information for a single `Card` including `Comments`
* `POST /api/cards` --------> `CardsController#create` - create a `Card`
* `PATCH /api/card/:id` ----> `CardsController#update` - update a `Card`
* `DELETE /api/card/:id` ---> `CardsController#destroy` - destroy a `Card`

###  `comments`
* `POST /api/comments` --------> `CommentsController#create` - create a `Comment`
* `DELETE /api/comment/:id` ---> `CommentsController#destroy` - destroy a `Comment`

## NOTE:
Because a user cannot view `List`, `Card`, or `Comment` objects without being inside a `Board`, the `BoardsController#show` method will be doing a lot of the heavy lifting by fetching all of the appropriate data via `ActiveRecord`'s `.includes` method and passing the resulting JSON object to state