# Service Layer:

The business methods were implemented, knowing that they could be accessed by the application user from the frontend. These methods were mainly retrieved from the use case diagrams and include login, logout, uploadArtWork, ascending and descending filtering, sorting by price, etc. The argument inputs of these methods are not objects, but mainly Strings, integers or double, since those are the data types an application user can input in the frontend. Then, these inputs are used inside the business methods to access the object by methods such as findByName(String name) which will return the ApplicationUser object. Moreover, each time a change is made to an object inside a business method, this object is saved to the appropriate object repository to ensure the changes are saved in the server.

# RESTful Controller:

An important design decision is in the conversion of objects to DTOs. In the case of a bidirectional association between two classes, only one end of the association was transformed into a DTO. Otherwise, it would create an infinite recursion.