# Backend Routes

## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns the user information for a single user
* `POST /api/users` - sign up new user

### `session`
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `listings`
* `GET /api/listings` - returns relevant listings (filtered by `query` / `params`)
* `GET /api/listings/:id` - returns a listing
* `POST /api/listings` - creates a listing
* `PATCH /api/listings/:id` - edit a listing
* `DELETE /api/listings/:id` - remove a listing

### `favorites`
* `POST /api/favorites` - favorite a listing
* `DELETE /api/favorites` - remove a listing from favorites