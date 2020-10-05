Use Case 2: Sell Artwork

Use Case 3: Confirm Order

Use Case 4: Browse

**Requirement 1.3**

The online art gallery system shall provide the ability for the users to log in with their username and password or log out of their profile.

**Basic Path** 
1. User navigates to the online gallery web-site and is welcomed with a login window.
2. User inputs his/her correct username and password.
3. Online gallery system redirects the user to the main page of the web-site
4. When done, User logs out of his profile.

**Exception Path** 
1. User navigates to the online gallery web-site and is welcomed with a login window.
2. User inputs an incorrect username and password.
3. User is prompted with a message stating that his/her credentials are invalid and the online gallery system proposes to send a password reset email to the user.
   3.a User declines and is redirected to the login page.
   3.b User accepts and inputs his email for a password reset.


**Requirement 2.3**

As a customer, I would like the online art gallery system to provide the ability to buy any art pieces showcased in the online art catalog.

**Basic Path** 
1. User browses through the online catalog.
2. User chooses the articles to put in the shopping cart.
3. User navigates to the shopping cart and checks out by entering his/her credit card credentials.
4. User receives a confirmation email and receives or picks up the order.

**Exception Path** 
1. a. User decides to not buy any art piece and leaves the online art gallery.
1. b. User inserts credit card credentials and an error occurs.
1. b. 1. User tries to reenter the card credentials.
1. b. 2. User contacts bank to verify if there is any issue with his/her account.
1. c. User does not find the desired article in storage.
1. c. 1. Visit the website at a later time to check if the art piece came back to the inventory.
1. c. 2. Contact the gallery to get more information on the desired article.