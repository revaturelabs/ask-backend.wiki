 The Question package provides a model for questions and endpoints to access them as well as methods to insert new data to the database. It consists of: Question class- model for questions this also includes join table for associated question tags. 

### QuestionConflictException 
***
An exception intended to be thrown when database integrity is compromised. 

### QuestionNotFoundException 
***
An exception intended to be thrown when a question is not present in the database. 

### QuestionController 
***
a controller class with endpoints foe Questions and methods linking them to the service layer. 

### QuestionJsonDeserializer
***
 a class to handle incoming data from the front end to meet class expectations. 

### QuestionRepository
*** 
Extends JPA repository class. 

### QuestionService
*** 
Interface with methods for accessing a database. 

### QuestionServiceImpl 
***
Implements the QuestionService interface. 