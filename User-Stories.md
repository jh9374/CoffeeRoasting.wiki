# User Stories
# Authentication
## Login
As a user, I want to be able to login via form so I can access my profile, purchase, and write reviews
### Questions
* How can user login?
  * User can login via form that will request username and password
* What happens if user enter's wrong username or password?
  * User will get an error on the form indicating that the credentials did not match
* What if user does not have an account when on this form?
  * There will be a link below the form, asking user to open signup form if they do not have an account
* Will we use session-based or token-based authentication?
  * We will have session-based authentication.
* What happens after user logs in?
  * User will be redirected from landing page to products page and see all products, ratings and reviews
### Acceptance Criteria
* When user want's to login, user will click on login button to show login form
* When user enters the wrong credentials, user will see errors display on form
* When user clicks on signup link in login form, the login form will close and the signup link will open
* When user is logged in and refreshes page, user will remain logged in
* When user logs out, navigation to their profile will redirect to landing page at "/" route
* After login, user should be on products page and be able to create a review
## Sign Up
As a user, I want to be able to sign up via a form to gain privileges to use site
### Questions
* What happens if username or email already exists?
  * User will get error message on form indicating that this user already exists and asking them to go to login form to login
* What happens if passwords don't match up, or password strength is low?
  * User will get error message on form indicating that passwords are not the same
  * User will get an error message on form indicating that the password strength is low with a reminder of which characters to use
* What will happen after a user signs up?
  * User will be redirected to the profile page and encouraged to complete profile
* What if user does not complete profile
  * User will be able to maneauver through site as an authenticated user
### Acceptance Criteria
* During signup, if user already has an account with that username or email, they will be prompted to login
* During signup, if user enters the confirmed password incorrectly, they will get an error message
* During signup, if user's password strength is low, there will be an error displayed
* After sign up, user should see their blank profile page and will be asked via an alert of some kind to kindly complete profile
* If profile is not complete, user should be able to do all functions of a logged in user, but not be marked as a roaster
## Logout
As a user, I want to log out so that I can close my session
### Questions
* What happens when user logs out?
  * User will be redirected to landing page on "/" route
* What happens to the auth token and session token? 
  * Session token will be set to null and auth token 
## Not Authenticated User
As a user, who has not signed up or logged in, I want to see the products, ratings, reviews and roaster profiles
### Questions
* What can an unathenticated user access?
  * User can not make modifications and can only view products page, individual product, and Roastery page
* What if an unauthenticated user attempts to create a review or purhcase
  * User should not be able to see those options but if attempted, will be see an alert to login/signup
### Acceptance Criteria
* Unauthenticated user should not be able to create a review on products page, should not be able to purchase wnen on the individual product page
* Unauthenticated user should not be able to see the purchase or create review options
# WebApp Features
## User Profile
As a user, I want to be able to have a personal page so I can access my personal data, all my reviews, orders, and/or products
### Questions
* What will the user see on their profile page?
  * Their personal info and options to update personal info and profile picture
* Will user be able to see their reviews?
  * User will be able to see their reviews and update or remove them
* Will user be able to see their orders if any?
  * User will be able to see their orders in the orders section and cancel them before shipping status
* Will the user be able to see their likes for products or reviews?
  * User will be able to see their likes for both products and reviews
  * User will have a "liked Coffee" section and a "Liked Reviews" section
* Will user be able to create their own Roastery?
  * User will be able to set themselves as Roasters through a provided form to fill out their Roaster data
### Acceptance Criteria
* When on the profile page, user will be able to edit their personal information
* When on the Profile page, user should have a review section with all their user's reviews
* When on the Profile page, user should have an orders section with all the user's orders and statuses
* When on the Profile page, user should have a "Liked Coffee" and "Liked Reviews" section that displays the user's likes in both categories
* Profile page should have an option to let user toggle a form to set their roaster info
## Roastery Profile
As a user, I want to have a roastery profile so that I can showcase my Roastery, list my products, and manage orders
### Questions
* Where can the user create, see/edit/remove their products?
  * User will see a section that lists their products with a pair of buttons to edit or remove
  * User will be prompted with a notification before completely removing item
* Can the user add/remove more images to their Roastery Profile to showcase their items?
  * User will be able to access a form to add more images
* Can Roaster add more details to their products?
  * User will be able to add details during the creation and editing of the individual products via form
* Can Roaster manage orders here?
  * User will have an orders section and be able to edit the status of the order
### Acceptance Criteria
* Roastery Profile will show a products section with the list of products, a form that allows for creation of new products, and each product should have two buttons to allow for editing or removal of item. Before removal, should show a prompt
* User should be able to toggle an add images form to add/remove images and then see updated images on profile
* User will have a form with certain criteria to fill out per coffee product along with a section to freely describe the product
* User will have an orders section on their page and will be able to see all orders in all statuses.
## Reviews
As a user, I want to be able to review coffee, so I can help bring a unique perspective to the coffee
### Questions
* Where will user be able to create a review?
  * User will be able to create a review on the specific product's page via form and will be able to add images
* Where can user edit or remove my review?
  * User will be able to edit/remove their reviews through their profile page/or on the product's page
* Where can user see my reviews?
  * User will be able to see their reviews on their profile or on the product's page
### Acceptance Criteria
* When user is on the individual product's page, they should be able to toggle a form that will allow them to add a review, and after posting, be able to edit or remove
* User should be able to edit their review on their profile page in the reviews section or on the product that was reviewed
* User should only be able to see their reviews on their profile or on the product's page
## Products
As a user, I want to see products so that I can easily review or read their reviews
### Questions
* Where will the products be displayed?
  * Products will show on the "/products" route
* What order will they be displayed as?
  * Option to sort alphabetically and price
* What will each product be shown as?
  * Each product will show up as a tile with an image, roastery name, their rating, and price information
* Will product tiles have a clickable action?
  * Each tile will redirect user to specific product page
### Acceptance Criteria
* When I navigate to the "/products" page, there will be a list of coffee products
* While on the products page, I will see options to sort products either alphabeticaly or by price
* When on the "/products" page, I will see each product as a tile with an image, the roaster's name, the price and the rating
* When I click on a single product, I will be directed to the product's page to see more details
## Product Page
As a user, I want each product to have their own page so I can read it's content (like reviews) and make my decision to purchase or not
### Questions
* What will the product page display?
  * The product page will be on the "/products/productId" route whre I can see the product images, it's details like (price, description, sweetness, acidity, mouthfeel, flavour) along with reviews and rating
* What can I do on the product page?
  * Besides viewing product details, you can add a review, purchase the product, or go to Roaster's profile
### Acceptance Criteria
* When I navigate to the individual product page "/products/productId", I will see the individual product's page with only information pertaining to that product along with reviews, a purchase option, and ability to got to Roaster's page
* When on this page, I will be able to add the product to my cart for purchase, I will also be able to add/edit/remove  review
## Purchase
As a user, I want to be able to purchase coffee so I can try and review it
### Questions
* Where can the user add an item to cart?
  * Once user has submitted the add request on the product's page, then the product will be added to cart
* Where can the user access this cart?
  * User can access cart by clicking on button and being directed to cart page
* What does the checkout process look like? (Actual card transactions will be a future implementation)
  * On cart page, user can view items in cart and remove them. Once list is set, user can click purchase and it will process the purchase and send an order update to Roastery
* Where can user see order status
  * User can see orders' status in the profile page in the order's section
### Acceptance Criteria
* When I add an item to my cart on the product's page, I want to see my cart icon and value increase based on items added
* When I logged in, I can see a cart icon on my nav bar regardless if I have any items and I can click and go to the cart's page
* When I am on the cart's page, I can review my items and then click somewhere to continue purchase which will submit my order
* When I am on my profile page, I can see my order's status under the order's section
## Likes
As a user, I want to be able to like reviews and coffee's so that I can show my appreciation and see them on my profile
### Questions
* What can the user like?
  * The user can like reviews and coffee products
* Where can the user see their likes?
  * The user can see their likes on their profile or on the product's page
* Can the user remove a like?
  * The user can like or dislike on either review or coffee products
### Acceptance Criteria
* When I see a review or product I like, I will press the like button and it will change the color indicating that I liked the review
* When I want to unlike a product or review, I will press the like button and it will revert to it's original color indicating a successful unlike