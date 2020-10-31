### October 4th, 2020
* Attendance: Ahmad Siddiqi, Asmaa Jerroumi, Gurdashan Singh, Ryad Ammar, Vadim Tuchila
* Chairperson: Vadim Tuchila
* Secretary: Asmaa Jerroumi

**Agenda:**
1. Discuss the requirements and cut them out to a total of 15.
2. Make use case diagrams out of the requirements.
3. Fix the domain model.
4. Discuss ORM and implementation of the tables.

**Minutes:**

* Discussed all the requirements:
* * Agreed on following the template of user stories and system requirements.
* * Cut down the requirements to the 15 most important ones.
* * Went over each requirement as a team and made sure everyone agrees.
* * Numbering convention for the requirements:
* * * 1 -> System requirements
* * * 2 -> User stories

* Making use case diagrams:
* * Agreed on using this tool to make use case diagrams: https://app.diagrams.net/?fbclid=IwAR39NtPGeb8B-U5wMwx6-i16F5BvNb0Uo3aAk0OQT6RseSX9E9PsWCMOE9M
* * Decided to make 2 different diagrams: 
* * * The first one mainly focuses on the common use cases between the artist and the customer.
* * * The second diagram focuses on the customer, such as on his/her experience in the website (sorting, filtering,..). This diagram will also show anything related to order management.
* * For both diagrams, we agreed to use a generalization for the artist and the customer to show the use cases that they share.

Action Items:
* Note the suggestions to modify the model [everyone]


### October 5th, 2020
* Attendance: Ahmad Siddiqi, Asmaa Jerroumi, Gurdashan Singh, Ryad Ammar, Vadim Tuchila
* Chairperson: Ryad Ammar
* Secretary: Asmaa Jerroumi

**Agenda:**
1. Fix the domain model.

**Minutes:**

* Fixed the domain model (all the team members agreed on design decisions)

Action Items:
* Attend the tutorial and understand the persistence layer and testing


### Meeting Minutes October 6th

* Attendance: Ahmad Siddiqi, Asmaa Jerroumi, Gurdashan Singh, Ryad Ammar, Vadim Tuchila
* Chairperson: Vadim Tuchila, Asmaa Jerroumi, Gurdashan Singh, Ryad Ammar
* Secretary: Ahmad Siddiqi

**Agenda:**
1. Make the model with UML LAB.
2. Modify Use case diagrams and the requirements.
3. Connect the Application with Heroku.
4. Make the persistence layer using CRUD operations.



**Minutes:**

*Domain Model
* * Implemented the Domain Model using UML lab.
* * Took out the chat message system from the model
* * Added Notification handler for logging out purpose after inactivity

* Discussed all the requirements:
* * Changed the user requirement by adding a nonfunctional requirement.
* * changed the Use case diagram by omitting the chat message function.

* Making use case diagrams:
* * Edited the Use case diagram to take out the chat message functionality.

* Heroku setup:

* * Successfully linked the application with the DB.
  


### Meeting Minutes October 7th

* Attendance: Ahmed Siddiqi, Asmaa Jerroumi, Gurdashan Singh, Ryad Ammar, Vadim Tuchila
* Chairperson: Gurdashan Singh, Ryad Ammar, Ahmad Siddiqi
* Secretary: Asmaa Jerroumi

**Agenda:**
1. Fix the deployment on Heroku
2. Start the persistence testing


**Minutes:**

*Domain Model
* * Changed the domain model for second time with UML Lab
* * No compilation errors

* Deployment on Heroku worked and Travis CI builds successfully.
* * However, the application does not run and local host does not run either.



### Meeting Minutes October 8th

* Attendance: Ahmed Siddiqi, Asmaa Jerroumi, Gurdashan Singh, Ryad Ammar, Vadim Tuchila
* Chairperson: Ryad Ammar, Ahmad Siddiqi, Gurdashan Singh
* Secretary: Asmaa Jerroumi

**Agenda:**
1. Fix Heroku deployment
2. Fix Domain model



**Minutes:**

*Domain Model
* * Associations were erroneous, so we had to re-do the domain model.

  
  ### Meeting Minutes October 9th

* Attendance: Ahmed Siddiqi, Asmaa Jerroumi, Gurdashan Singh, Ryad Ammar, Vadim Tuchila
* Chairperson: Ryad Ammar, Ahmad Siddiqi, Gurdashan Singh
* Secretary: Asmaa Jerroumi

**Agenda:**
1. Make the persistence
2. Test the persistence



**Minutes:**

*Domain Model
* * We are having issues with the JPA annotations according to the TA. Unfortunately, we still cannot figure out how to fix them. This is also causing issues with the unit testing of the persistence layer that are not passing.
