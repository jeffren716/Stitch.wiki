# Routes

## API Endpoints

### `users`

   * `POST /api/users` - create new user
   * `GET /api/users/:id` - shows a user's stream page

### `session`

   * `POST /api/session` - log in
   * `DELETE /api/session` - log out

### `channels`

   * `GET /api/channels` - index of all available channels
   * `GET /api/channels/:id` - show page of a channel, giving an index of all streamers for that channel

### `follows`

   * `GET /api/users/:id/follows` - all of a user's follows
   * `POST /api/users/:id/follows/:id` - add a follow
   * `DELETE /api/users/:id/follows/:id` - delete a follow