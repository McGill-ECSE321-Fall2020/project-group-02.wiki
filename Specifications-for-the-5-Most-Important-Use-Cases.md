## Use Diagram 1
![alt text](https://github.com/McGill-ECSE321-Fall2020/project-group-02/blob/master/images/Diagram%201.png?raw=true)
## Use Diagram 2
![alt text](https://github.com/McGill-ECSE321-Fall2020/project-group-02/blob/master/images/Diagram%202.png?raw=true)


## Author: Mohamed Ryad Ammar
**Requirement 1.3**

The online art gallery system shall provide the ability for the users to log in with their username and password or log out of their profile.

**Basic Path** 
1. User navigates to the online gallery website and is welcomed with a login window.
2. The User inputs his/her correct username and password.
3. Online gallery system redirects the user to the main page of the website.
4. When done, the User logs out of his profile.

**Exception Path** 
* 2.a User inputs an incorrect username and password and is prompted with a message stating that his/her credentials are invalid and the online gallery system proposes to send a password reset email to the user.
 *  2.a.1 User declines and is redirected to the login page.
 *   2.a.2 User accepts and inputs a valid email address for a password reset, the notification handler sends a password reset link is sent to this address.
   * 2.a.3 User accepts and inputs an invalid email address for a password reset, the notification handler does not send an email to this address.

## Author: Asmaa Jerroumi
**Requirement 2.3**

As a customer, I would like the online art gallery system to provide the ability to buy any art pieces showcased in the online art catalog.

**Basic Path** 
1. User browses through the online catalog.
2. User chooses the articles to put in the shopping cart.
3. User navigates to the shopping cart and checks out by entering his/her credit card credentials.
4. User receives a confirmation email and receives or picks up the order.

**Exception Path** 
* 2.a User decides to not buy any art piece and leaves the online art gallery.
* 2.b The user inserts wrong credit card credentials and an error occurs.
* 2.b.1. User tries to reenter the card credentials.
* 2.b.2. User contacts bank to verify if there is any issue with his/her account.
* 2.c The user does not find the desired article in storage.
* 2.c.1. User visits the website at a later time to check if the art piece came back to the inventory.
* 2.c.1 User contacts the gallery to get more information on the desired article.


## Author: Vadim Tuchila
**Requirement 1.1**

The online art gallery system shall provide the ability to upload art pieces by the artist on the catalog page so that the artworks can be displayed to the customers.

**Main Success Story** 

1. Registered user chooses the option to upload his artwork to the online gallery by navigating to the "Upload Artwork" page
2. User chooses the information about his/her artwork (title, description, image, sell price, collection(optional))
3. User confirms the upload of the artwork to the online gallery by pressing a button on the "Upload Artwork" page
4. Online Gallery System adds the data inputted by the user (the artwork information) to the online gallery system's server (database)
5. Online Gallery System updates the gallery system by adding the newly uploaded artwork (by the registered user) to the online gallery's catalog

**Exception Path** 

2. a. User tries to input file(s) with an incompatible type (e.g. a .pdf file for artwork images instead of .png or .jpg)
    --2. a. 1. Online Gallery System shows an error message that indicates the format of the file(s) that need(s) to be inputted by the user
3. a. User didn't fill a certain required field (e.g. artwork price) or didn't upload a required file (e.g. artwork image)
    --3. a. 1. Online Gallery System shows an error message indicating all of the required fields that must be filled by the user
4. a. Online Gallery System fails to upload the data to the system's server (database)
    --4. a. 1. Online Gallery System displays an error message explaining that there was a network connectivity issue
          --4. a. 1. a. Online Gallery System indicates in the error message that the connectivity issue is caused by a problem on the gallery's server's end
          --4. a. 1. b. Online Gallery System indicates in the error message that the connectivity issue is caused by a problem on the user's network's end
5. a. Online Gallery System fails to upload the user's newly added artwork to the gallery's online catalog
    --5. a. 1. Online Gallery System waits for a short moment and then tries to upload it once again till the moment the artwork is successfully displayed

## Author: Ahmad Siddiqi
**Requirement 1.5**

The online art Gallery system should send an order confirmation within 2 minutes after an order is placed.

**Basic Path** 
1. User navigates to the checkout page and successfully enters their details and pays for their items.
2. The Notification system collects main elements from the order such as order number, the purchased items, payment method, billing address and the delivery address.
3. The Notification system then makes an order summary with those details and calculates the total cost of the order.
4. Lastly, the notification system sends the order summary to the customer to their provided email.

**Exception Path** 
* 1.a User does not enter their email.
 *  1.a.1 A small red text appears under the enter email textbox saying "Email is required"
* 2.b One of the text fields of user details is not filled out.
 *  2.b.1 User gets redirected to the checkout page to enter the missing details.

## Author: Gurdarshan Singh
**Requirement 2.0**

As a customer, I would like the online art gallery system to provide the ability to browse the art pieces showcased by all registered artists inside the catalog.

**Basic Path** 
1. Once logged in, the user is redirected to the main page of the online gallery website.
2. The User selects his preferred art piece collection to look through depending on what he is looking for.
3. If a more precise search is required, the User types what he needs in the search bar.
4. Once directed to the page whether it is by search or collection category, the User scrolls through the options and selects what he wants.

**Exception Path** 
* 2.a User inputs a search criteria that doesn't match any item present in the catalog.
 *  2.a.1 User is directed to a page showing the following message: "Could not find what you are looking for.".
* 2.b User chooses a collection that doesn't contain any items in stock.
 *  2.b.1 User is directed to a page showing the following message: "All pieces in this collection are either unavailable or sold out.".
