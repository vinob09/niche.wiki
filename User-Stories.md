# Login
As a user, I want to create my own account so that I may log in.

Acceptance Criteria
* The login / signup function will be available via the header
* It will be a short form asking for username, email, and password
* Upon login / signup the form will redirect to the home page with a 'Welcome to niche, <user's first name>'

# Logout
As a logged in user, I want to logout from any page

Acceptance Criteria
* The logout function will be available via the header
* Upon user logout it will redirect to the home page

# Demo User
As a user, I want to be able to login via a demo user, so that I may view the benefits of having an account.

Acceptance Criteria 
* the demo login button will be available as an option on the user profile drop down
* The demo login will have it's own products, reviews, favorites, and shopping cart data loaded for examples.

# Home Page
As a user, I want to see a home page with random products, so that I may choose what to view.

Acceptance Criteria
* The home page will have a message for logged in users at the top: 'Welcome to niche, <user's first name>'
* The home page will load tiles of random products
* Each Product tile will have a preview image, the product name, price, an add to favorites button and an add to cart button


Bonus Criteria:
* Between the menu bar and the tiles of products, there should be a 'Most Loved' row of products ordered by highest rating

# Product's Page
As a user, I want to see a product page with the details, photos and reviews of a product so that I may decide to buy it or not.

Acceptance Criteria
* The page will be mainly divided into 3 sections.
> 1. Product Photos
> 2. Product pricing and description (add to cart button)
> 3. reviews
* If logged in and not the owner of the product: 
> * The add to cart button will be visible
> * The add to cart button will add the item to the current cart

# Add a Product
As a logged in user, I want to add my own product so that I may sell it.

Acceptance Criteria
* On the user profile menu there will be a 'Sell on niche' button
* The button will redirect to a /addproduct page with a form to enter the product's details
* The form submission will redirect to the new product's detail page

# User's Product Page
As a logged in user, I want a page for my personal products, so that I can edit and delete them.

Acceptance Criteria
* On the user profile menu there will be a 'Manage Products' button
* it will redirect the user to a page that displays their products on the site
> * if none exist, have an "add product" button
* Each product tile will have two buttons
> 1. Edit
> 2. Delete

# Reviews
As a user, I want to access to reviews so that I may see each product's reviews on their page.

Acceptance Criteria
* The product's detail page will show all of the reviews tied to that product
* if logged in, users who do not own the product should be able to enter a review (once per product)
* if logged in, users who wrote a review should be able to edit their personal review
* if logged in, users should be able to delete their own review from the product's page

# Shopping Cart
As a user, I want to add items to a shopping cart so that I may checkout multiple items at a time.

Acceptance Criteria
* The shopping cart will be available via it's own button at the header of each page
* All Users will be able to add items to the shopping cart via the "add to cart" button 
* Users can view their shopping cart and remove items as needed
* Users should be able to perform a transaction to complete their purchase from the shopping cart page

# Favorites Page
As a user, I want the ability to save products as favorites so that I may view them all in one page at a later time.

Acceptance Criteria
* The favorites page will be accessible via the user login drop drown
* Users should be able to favorite products via the product page and detail page
* Users should be able to delete products via the favorites page