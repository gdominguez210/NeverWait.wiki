## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `Users`
* `GET /` `api/users/:id`
* `POST /` `api/users`
### `Session`
* `POST /` `api/session`
* `DELETE /` `api/session
### `Restaurants`
* `GET /` `api/restaurants/`
* `POST /` `api/restaurants/`
* `GET /` `api/restaurants/:id`
* `PATCH /` `api/restaurants/:id`
* `DELETE /` `api/restaurants/:id`
### `Reviews`
* `GET `/ `api/restaurants/:restaurant_id/reviews`
* `GET `/ `api/restaurants/:restaurant_id/reviews/:id`
* `POST `/ `api/restaurants/:restaurant_id/reviews`
* `PATCH `/ `api/restaurants/:restaurant_id/reviews/:id`
* `DELETE `/ `api/restaurants/:restaurant_id/reviews/:id`
### `Favorites`
* `GET /` `api/favorites`
* `POST /` `api/favorites`
* `DELETE /` `api/favorites`
### `Reservations`
* `GET /` `api/reservations`
* `GET /` `api/reservations/:id`
* `POST /` `api/restaurants/:restaurant_id/reservations`
* `PATCH /` `api/reservations/:id`
* `DELETE /` `api/reservations/:id`