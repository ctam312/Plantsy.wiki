# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Product Listing (full CRUD)

### Create Product

* As a logged in user, I want to be able to post new Product Listing.
  * When I'm on the `/plants` page:
    * I can write and submit a new Plant.

### Viewing Product

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Plants.
  * When I'm on the `/plants` page:
* As a logged in _or_ logged out user, I want to be able to view a Plant.
  * When I'm on the `/plants/:plantId` page:
    * I can view the content of the Plant

### Updating Product

* As a logged in user, I want to be able to edit my Plant Product by clicking an Edit button.
  * When I'm on the /plants/:plantId
    * I can click "Edit" to make permanent changes to Plant Products I have posted.
      * So that I can fix any errors I make in my Plant Listing.

### Deleting Product

* As a logged in user, I want to be able to delete my Plant Product by clicking a Delete button associated with the Plant.
  * When I'm on the the /plants/:plantId
    * I can click "Delete" to permanently delete a Plant Product I have posted.


## Comments/Reviews (full CRUD)

### Create Comments/Reviews
* As a logged in user, I want to be able to post new comments and reviews on a product listing.
  * When I'm on the `/plants/:plantId` page:
    * I can write and submit a new comments and/or review.
    * URL: /plants/:plantId/review

### View Comments/Reviews

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Plants and its associated Comments/Reviews.
  * When I'm on the `/plants/:plantId/reviews` page:
    *I can view the content of the plant listing, as well as the associated comments and/or reviews


### Updating Comment/Review

* As a logged in user, I want to be able to edit my comments/reviews by clicking an Edit button.
  * When I'm on the /plants/:plantId page:
    * I can click "Edit" to make permanent changes to comments/reviews I have posted.
    * URL: /reviews/:reviewId page

### Deleting Comment/Review

* As a logged in user, I want to be able to delete my comment/reviews by clicking a Delete button associated with the Plant.
  * When I'm on the the /plants/:plantId
    * I can click "Delete" to permanently delete a comment/review I have posted.

## Shopping Cart (partial CRUD)

### Create Comments/Reviews
* As a logged in user, I want to be able to post new comments and reviews on a product listing.
  * When I'm on the `/plants/:plantId` page:
    * I can write and submit a new comments and/or review.
    * URL: /plants/:plantId/review

### View Comments/Reviews

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Plants and its associated Comments/Reviews.
  * When I'm on the `/plants/:plantId/reviews` page:
    *I can view the content of the plant listing, as well as the associated comments and/or reviews

## Search (partial CRUD)

### Create Search Query
* As a logged in user, I want to be able to search for plants
  * When I'm on the `/plants` page:
    * I can enter keywords into a search bar
    * I can see a message error if no results are found from search query

### View Comments/Reviews

* As a logged in _or_ logged out user, I want to be able to view plants and its associated price, 
and/or amount of comments/reviews.
  * When I'm on the `/plants` page:
    * I can view the content of the plant listing, as well as the associated comments and/or reviews
    * I can sort results by price or name
    * I can click on results to view plant listing details


















