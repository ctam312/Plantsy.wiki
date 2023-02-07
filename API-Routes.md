# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Products
* A logged in user may create a new Product Listing by submitting a form.
  * POST /api/products

A logged in or logged out user may view a selection of the most recent Products.

GET /api/products
A logged in user may view a specific Product by visiting /plants/:plantId

GET /api/products/:plantId
A logged in user may edit their own Product Listing by submitting a form.

PATCH /api/products/:plantId
A logged in user may delete their own Product Listing.

DELETE /api/products/:plantId
Reviews
A logged in user may create a new Review by submitting a form.

POST /api/products/:plantId/reviews
A logged in or logged out user may view a selection of the most recent Reviews associated with a specific Product.

GET /api/products/:plantId/reviews
A logged in user may edit their own Review by submitting a form.

PATCH /api/reviews/:reviewId
A logged in user may delete their own Review.

DELETE /api/reviews/:reviewId
Cart
A user may add a Product to their shopping cart by clicking a button on the Product detail page.

POST /api/cart
A user may edit the quantity of Products in their cart by adding or deleting Products. The total pricing and quantity will dynamically update.

PATCH /api/cart
Search
A user may search for Products by entering keywords into a search bar on the Products page.

GET /api/products?search=keywords
A user may view a list of relevant search results, including product name and may sort results by price or name.

GET /api/products?sort=price/name
