# Front-End Routes

This web app uses the following front-end routes to create a single-page-app-like feel for the user for specific features.

## Plant Listing (full CRUD)

### Create Plant

* As a logged in user, I want to be able to post new Plant Listing.
  * `POST /api/plants`

### Viewing Plant

* As a logged in or logged out user, I want to be able to view a selection of the most recent Plants.
  * `GET /api/plants`
* As a logged in or logged out user, I want to be able to view a Plant.
  * `GET /api/plants/:plant_id`

### Updating Plant

* As a logged in user, I want to be able to edit my Plant Listing by clicking an Edit button.
  * `PUT /api/plants/:plant_id`

### Deleting Plant

* As a logged in user, I want to be able to delete my Plant Listing by clicking a Delete button associated with the Plant.
  * `DELETE /api/plants/:plant_id`

## Comments/Reviews (full CRUD)

### Create Comments/Reviews

* As a logged in user, I want to be able to post new comments and reviews on a plant listing.
  * `POST /api/plants/:plant_id/reviews`

### View Comments/Reviews

* As a logged in or logged out user, I want to be able to view a selection of the most recent Plants and its associated Comments/Reviews.
  * `GET /api/plants/:plant_id/reviews`

### Updating Comment/Review

* As a logged in user, I want to be able to edit my comments/reviews by clicking an Edit button.
  * `PUT /api/reviews/:reviewId`

### Deleting Comment/Review

* As a logged in user, I want to be able to delete my comment/reviews by clicking a Delete button associated with the Plant.
  * `DELETE /api/reviews/:reviewId`

## Shopping Cart (partial CRUD)

### Add to Cart

* As any user, I want to be able to add the plant to my shopping cart when I am visiting any plant detail page, after adding a plant it will redirect me to the cart page
  * `POST /api/cart`

### Delete Plant

* When I’m on the ‘/cart’ page:
  * `DELETE /api/cart/:plant_id`

## Search (partial CRUD)

### Create Search Query

* As a logged in user, I want to be able to search for plants
  * `GET /api/plants?q=<query>`

### View Search Query

* As a logged in or logged out user, I want to be able to view plants and its associated price, and/or amount of comments/reviews.
  * `GET /api/plants?q=<query>&sort=<sort>`
