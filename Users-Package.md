The users object is the object that has an ID, username, password.

### UserController
***
The UserController is a part of the Model-View-Controller design pattern where it handles all the HTTP requests from the front-end in a RESTful matter. This file uses the UserService object to utilize the CRUD functions which is how a user can manipulate the data on the front-end.

### UserService
***
The UserService is an interface for the CRUD (Create, Read, Update, Delete) functions of the user that you use in the UserController. You can implement the functions to create a user, read their data, update it, and/or delete the user. The implementation of UserService needs the User object, and the two exceptions: UserNotFoundException and UserConflictException.

### UserRepository
***
UserRepository is an interface that extends the JpaRepository, which, through Spring's Inversion of Control, is where in UserService it injects its implementation of findAllUsers and findById functions. It also connects to the H2 database which is the internal database used for this project.

### UserJsonDeserializer
***
This is used to deserialize JSON data sent from the front-end to manipulate data using the functions from UserService. This overrides the default deserialize method used so that the user's ID does not have to be transferred to the front-end.

### UserNotFoundException
***
UserNotFoundException is a RuntimeException that is thrown when none of the functions in UserServices is able to find the user by their ID.

### UserConflictException
***
UserConflictException is another RuntimeException thrown when a user tries to update with the same exact data as their row present in the database.