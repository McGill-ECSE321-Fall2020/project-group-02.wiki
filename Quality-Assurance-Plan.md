## Test Coverage Criteria 
As decided by the whole team, the test coverage criteria for the application's business methods implemented in the backend must achieve a result of at least 60% total coverage in order to satisfy the majority of the cases able to be executed inside the application.
More on that, though a 60% test coverage might not represent the utmost perfection in the application functionalities' workings, it nonetheless permits to confirm the fact that most of the scenarios that are to be run by the user would behave according to expectations without letting any obvious errors disturb the flow execution of the app.

## Unit Testing Approach 
When it comes to unit testing, a team decision was made to implement the unit tests using the Mockito framework, a mocking framework for unit tests written in Java, in order to emulate the functionalities of some business methods. Furthermore, JUnit is the main testing framework of choice that will allow asserting the validity of the tests through the use of hooks and assertion statements. Additionally, the JUnit framework has the crucial capability of adequately evaluating the coverage for each of the business methods giving live results on which the team will concentrate with the goal of reaching and surpassing the initially imposed test coverage criteria of 60% presented in the previous section.

### Business Methods for Testing
* Create user
* Log in user
* Log out user
* Set user role
* Get all users
* Get user by username
* Update user's payment credentials
* Update user's address(es)
* Upload artwork to the gallery
* Delete item from gallery
* Create new artwork collection
* Add artwork (item) to user's (specifically, customer's) shopping cart
* Remove artwork (item) from user's (specifically, customer's) shopping cart
* Get all items from customer's shopping cart
* Set user's balance
* Get user's balance
* Order checkout (execute an order)
* Get art gallery's profit amount
* Get art gallery
* Create an admin (service provider) for the art gallery

## Additional Quality Assurance Procedures
Among other software testing activities, the team regularly organizes meetings whose role is to evaluate code by another member of the team with a conceptual goal of solving the problems encountered during the development process. Such code review sessions not only allow members to explore coding techniques of their colleagues in order to improve on their own but to also employ the art of effective communication 



