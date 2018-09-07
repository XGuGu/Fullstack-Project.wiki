## Frontend Routes

### `Sign In/Up`
+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `Feed Pins`

### `User`
+ `/users/:userId`
  + `User Profile`

### `Pins`
+ `/pins/new`
  + `Create new pin`
+ `/pins/:pinId`
  + `show pin`
+ `/pins/:pinId/edit`
  + `Edit the pin`

### `Board`
+ `/boards/new`
  + `Create new board`
+ `/boards/:boardId`
  + `show board`
+ `/boards/:boardId/edit`
  + `Edit the board`

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `POST /api/users` - sign up
+ `GET /api/users/:user_id` - returns a single user information

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `pins`
+ `GET /api/pins` - returns relevant pins
+ `GET /api/pins/:id` - returns pin
+ `POST /api/pins` - creates a pin
+ `PATCH /api/pins/:id` - edit a pin
+ `DELETE /api/pins/:id` - remove a pin

### `boards`
+ `GET /api/boards` - returns relevant boards
+ `GET /api/boards/:id` - returns board
+ `POST /api/boards` - creates a board
+ `PATCH /api/boards/:id` - edit a board
+ `DELETE /api/boards/:id` - remove a board

### `follow`
+ `POST /api/users/:user_id/follow` - follow a user
+ `DELETE /api/users/:user_id/follow` - unfollow a user
