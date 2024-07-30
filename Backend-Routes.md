# API Backend Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
Upon navigating to the application, current users may sign up to the application with a short form, or log onto their existing account.

### Get the Current User
Returns information about the current user in the session.
* `GET /api/session`

### Log In a User
Logs in a current user with valid credentials and returns the current user's
information.
* `POST /api/auth/login`

### Log Out a User
Log out the current user.
* `GET /api/auth/logout`

### Sign Up a User
Creates a new user, logs them in as the current user, and returns the current
user's information.
* `POST /api/auth/signup`

## Products & Categories
A logged in user may view all store Products, and has the ability to also create, update and delete one of their own Products. A user that is not logged in may view all store Products and get all the details of any one product. 

### Get all Products
Returns all products.
* `GET /api/products` 

### Get all Categories
Returns all categories.
* `GET /api/categories`

### Get all Products by a specific Category
Returns all products listed under the specified category.
* `GET /api/products/categories/:categoryId`

### Get all Products owned by the Current User
Returns all the products created by the current user. Requires authorized user permission.
* `GET /api/products/current`

### Get details of a Product by Id
Returns the details of a product by its specified id.
* `GET /api/products/:productId` 

### Create a Product
Creates and returns a new product. Requires an authenticated logged in user. 
* `POST /api/products` 

### Edit a Product
Updates and returns an existing product. Requires an authenticated & authorized user.
* `PUT /api/products/:productId` 

### Delete a Product
Deletes an existing product. Requires an authenticated & authorized user.
* `DELETE /api/products/:productId` 

## ProductImages
A logged in user with Products that are being sold on the application may upload and delete images to the product.

### Add an Image to a Product based on its Id
Creates and returns a new image for the product specified by id.
*  `POST /api/products/:productId/images`

### Delete an Image to a Product
Deletes an existing image for a product. 
* `DELETE /api/products/:productId/images/:imageId`

## Reviews
Users can view all reviews of a specific product, while logged in users that have purchased a product in the past may write a new review for that particular product. 

### Get all Reviews 
Returns all the reviews.
* `GET /api/reviews` 

### Get all Reviews by a Product's Id
Returns all the reviews that belong to a product specified by id.
* `GET /api/products/:productId/reviews`

### Create a Review for a Product based on the Id
Creates and returns a new review for a spot specified by id. Requires an authenticated logged in user with a past order for the product. 
* `POST /api/products/:productId/reviews` 

### Edit a Review 
Updates and returns an existing review written by the current authenticated user.
* `PUT /api/reviews/:reviewId` 

### Delete a Review
Deletes an existing review written by the current authenticated user.
* `DELETE /api/reviews/:reviewId` 

## ShoppingCartItems
Users may view, add to, update or remove products from their cart at any time. Requires an authenticated logged in user. 

### Get all Products currently in their ShoppingCart
Returns all products in the current user's cart. 
* `GET /api/cart/:userId`

### Add a Product to the ShoppingCart
Adds a product to the current user's cart specified by the product's id.
* `POST /api/cart/:userId/:productId`

### Delete a Product from the ShoppingCart
Removes a product from the current user's cart specified by the product's id.
* `DELETE /api/cart/:userId/:productId`

## Favorites
Users can browse products and add or remove them as a "favorite." Requires an authenticated logged in user.

### View all Favorites 
Returns all products that are "favorites."
* `GET /api/favorites`

### Add a Product as a Favorite
Adds a product to the "favorite" list.
* `POST /api/favorites/products/:productId`

### Delete a Product as a Favorite
Removes a product in the "favorite" list.
* `DELETE /api/favorites/products/:productId`

## PastOrders
Authenticated & authorized users may view past orders and can reorder any products from this page. 

### Get all PastOrders
Returns all product's purchased in the past.
* `GET /api/past-orders`

### Add a PastOrder to the ShoppingCartItems
Adds a past order product to a new shopping cart.
* `POST /api/cart/:purchaser_id/:productId`