# Backend Routes 

## HTML
- `GET /`-`StaticPagesController#root`

## API Endpoints

### `users`

- `GET / api/users`    to return all user information, including bookings, hosted properties, profile, etc
- `GET/ api/users/:id/bookings` to receive a users list of bookings
- `POST/ api/users/:id/bookings` to add a new booking to a user's list of bookings
- `POST / api/users`   to sign up a user
- `PATCH api/users/:id` to edit a user's profile
- `PATCH api/users/:id/bookings/:id` to edit a booking from user's list of bookings
- `DELETE / api/users` to delete a user account 
- `DELETE/ api/users/:id/bookings/:id` to delete a booking from a user's list of bookings

### `session`

- `POST / api/session`   log in 
- `DELETE / api/session` log out

### `listings`

- `GET / api/listings`     to view a list of all listings or filtered by specific criteria
- `GET / api/listings/:id` to view a specific listing
- `POST / api/users/:id/listings`    to add a new listing (by host) 
- `PATCH / api/users/:id/listings/:id`   to edit a listing (by host)
- `DELETE / api/users/:id/listings/:id`  to delete a listing (by host) 
 