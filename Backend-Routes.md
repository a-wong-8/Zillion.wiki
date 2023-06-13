## Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `listing`
+ `GET /api/listing` - returns relevant listing (filtered by `data`/`params`)
+ `GET /api/listing/:id` - returns listing
+ `POST /api/list` - creates a listing
+ `PATCH /api/listing/:id` - edit a listing
+ `DELETE /api/listing/:id` - remove a listing

### `saves`
+ `POST /api/save` - save a listing
+ `DELETE /api/save/:id` - remove a saved listing