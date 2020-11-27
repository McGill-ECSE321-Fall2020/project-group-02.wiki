## Architecture Model
![alt text](https://github.com/McGill-ECSE321-Fall2020/project-group-02/blob/master/images/Architectural%20Model.png?raw=true)

**Description:**
Our system uses a layered architecture design pattern where each layer either provides services for the layer above it and/or uses services from the layer below it. This pattern allows us to logically split our project into frontend, backend and persistence layers which will allow us to change the individual layers if needed. For instance, developing a new android frontend will be easier.

# Frontend

### Service provider 
Username: Ahmad Siddiqi
Password: abcABC123
Only he can create the collections as he acts as a manager of the art gallery

Artists can upload artwork and customers can browse through artworks as well as buy artworks using the checkout option. 



### Sign up Page
This is the first page and here the user can create his account using information such as username, email, password, address and roles. If the user already has an account, he has the option to proceed directly to the login page.

### Login Page
On this page, the user inputs his username and his password. If he logs in successfully, he will be redirected to the collections page.

### Collections Page
On this page, the user is shown all the collections present in our gallery. He can choose one specific collection of his choice and navigate to the corresponding items page associated with this collection. He also has the option to go to his shopping cart and his profile page from the header after successfully logging in.

### Items Page
This page displays all of the items present in the collection that the user selected from the Collections Page. Each item is displayed with the following properties: picture of the artwork, name of the artwork, name of the artist, price, and an option to add it to their shopping cart. From this page, it is also possible to go to the shopping cart, the profile page, and the collections page through the navigation bar.

### Shopping Cart Page
This page displays all the items that are present in the user's cart. Each item is displayed with the following: picture of the artwork, name of the artwork, the price, the quantity, and the total for that item. It is possible to navigate to the collections page and the profile page from it. At the bottom, there is a checkout button in order to proceed to the checkout page.

### Checkout Page
On this page, the user selects his preferred delivery method and the card he intends to pay with. It displays the subtotal, the taxes, and then the total of the order. From there, the user can click on the arrow to complete the transaction or click on the cancellation button in order to go back to the shopping cart page without paying for the products just as yet.

### Profile Page
This page displays all of the user's information: username, email, password, address, and payment credentials. The user has two options: proceed to the collections page or go to the edit page.

### Edit Page
On this page, the user has the option to change his address or to update his payment credentials. Once the changes have been made, the user can submit the changes and it will bring him back to the profile page.

### Create Collection Page
This page is only accessible to the admin of the gallery. The option to access this page will be shown in the navigation bar only if you have the role of the admin of the gallery. Once redirected to this page, the admin can create a collection by giving it a name, a description, and an image. After publishing the collection, he will be redirected to the collections page.

### Upload Artwork Page
This page is only accessible to artists. The option to access this page will be shown in the navigation bar only if you are an artist. Once redirected to this page, the artist can upload his artwork by giving it a name, a description, the dimensions, the creation date, the price, the collection name, and a picture of the corresponding art piece. After creating the item, he will be redirected to the collections page.


# Backend
The Backend provides services to the frontend through RESTful services. RESTful API methods in the Rest controller call methods in the service layer which communicates with the persistence layer (the database0 to manipulate the data of the application such as the artworks (items) or the users. The controller will only access the DTO layer without modifying the actual objects stored inside of the database.

## Rest Controller
The Rest Controller will execute all of the GET, POST, PUT, and DELETE requests from the frontend by mapping them to methods which in turn call the service layer.

## Business Services

### Login/Logout
If the user credentials match that of an existing user, he will log in successfully and his isLoggedIn attribute will be updated to true. No security measures have been implemented in these methods to prevent stealing accounts.

### Register Profile
The user inputs his username, email, password, address, and payment credential which effectively creates a new user in the system using that information.

### Update Profile
The user inputs his new address or payment credentials (credit card information) and this change is saved in the database.

### Browse Art Catalog
The user can browse all of the collections and items present in the gallery.

### Buy/Sell Artwork
The user can buy all of the artwork present in his shopping cart through checkout.

### Upload Artwork
An artist can upload his artwork in the gallery by providing the name, description, dimensions, create date, price, collection name, and image of his/her art piece.

### Choose Delivery
Once at the checkout, the user can choose between two options: Home Delivery or In-Store Pickup.

### Add to Shopping Cart or Remove from Shopping Cart
Once the user finds an item he likes, he can add the item to his shopping cart with a click of a button from the Items page. If the user changes his decision and decides to remove an item from the shopping cart, he can click a button either on the Items page that contains the item or directly from the shopping cart.

### Filter Artwork
The items can be filtered by price, artist, or collection.

### Sort Artwork
The items can be sorted by price in either an ascending or descending order.

### Manage Inventory
The admin can decide to create a new collection in the gallery and delete an item from the gallery.

# Persistence
It contains all of our model classes that are associated with a specific Heroku Database. They can be retrieved or saved. It communicates with the Backend with the use of CRUD repositories.
