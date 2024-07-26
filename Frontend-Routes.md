# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

### Home Page

This page displays a variety of products, a highlighted section for best sellers, as well as a navigation bar with a search bar, categories drop down button, favorites button, shopping cart button, and login/signup or an account menu button.  Each product has a preview Image, its price, and a favorite button. Logged in users can add products to their Favorites from this page._ only if the product does not belong to the currently logged in user_.

* `GET /`

## `/categories/category_id`

### Individual Category Page

This page displays a variety of products, pertaining to a certain category selected by the user, as well as a navigation bar with a search bar, categories drop down button, shopping cart, favorites button, and login/signup or an account menu button.  Each product has a preview Image, its price, review details, and a favorite button._if the product does not belong to the currently logged in user_. Users can navigate to a products detail page from this page.

* `GET /categories/:category_id`



## `/products/new-product`

### New Product Form Page

This page displays a form with which a logged in user can create a new product to be sold, as well as a navigation bar with a search bar, categories drop down button, favorites button, shopping cart, and an account menu button.

* `GET /products/new-product`
* `POST /products/new-product`

## `/products/my-products`
### User's Products Page

This page displays all of the current logged in users currently listed products, as well as a navigation bar with a search bar, categories drop down button, shopping cart, favorites button, and an account menu button.The user is able to view their listed products, edit products and delete their products on this page.

* `GET /products/my-products`
* `POST /products/my-products`
* `DELETE /products/my-products`

## `/products/:product_id`

### Product Detail Page

This page displays the specific details of a product, including it's images, list date, pricing, category, and all of the products review data, a Favorite button, as well as a navigation bar with a search bar, categories drop down button, favorites, shopping cart, and login/signup or an account menu button. The user is able to view the product details, add a product to their favorites, and add a product to their cart, with the ability to adjust the quantity._If the user has purchased the product already, the user will have the information to leave a review for the product or edit/delete an existing review if the user has not done so.

* `GET /products/:product_id`


## `/products/:product_id/review-form`

### Review Form Page

This page displays a form with which a user can leave a review on a specified product _if the user has not already left a review on this product_ , as well as a navigation bar with a search bar, categories drop down button, favorites button, shopping cart, and an account menu button. If a user has reviewed the specified product already, they can update their review on this page.

* `GET /products/:product_id/review-form`
* `POST /products/:product_id/review-form`

## `/shopping-cart`

### Shopping Cart Page

This page displays all of the products currently in the logged in user's shopping cart, as well as a navigation bar with a search bar, categories drop down button, favorites button, shopping cart, and an account menu button. The user has the option to delete any products from their cart, adjust quantities, and "complete" their purchase.

* `GET /shopping-cart`
* `DELETE /shopping-cart`

## `/favorites`

## Favorites Page

This page displays all of the logged in users Favorited products, as well as a navigation bar with a search bar, categories drop down button, favorites button, shopping cart, and an account menu button. The user can view all favorites, and will have the option to remove products from their favorites or add products to their cart from this page.

* `GET /favorites`
* `DELETE /favorites`


## `/past-orders`

###  Past Orders Page

This page displays all of the current logged in user's previous orders, as well as a navigation bar with a search bar, categories drop down button, favorites button, shopping cart, and an account menu button. The user can view previous orders, the included products, and their details. If the user has already left a review for a product, it will be displayed here with the option to edit or delete their review. If the user has not already created a review for a specific product, they can navigate to the review form from this page. The user also has the option to reorder completed purchases from this page.

* `GET /past-orders`