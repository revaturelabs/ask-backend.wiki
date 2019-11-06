The Tags package provides the model for tags and endpoints for accessing them as well as the methods for adding them to a database.
It consists of:
### Tag class 
***
model for tags.
### TagConflictException 
***
An exception intended to be thrown when the database experience a Data integrity exception.
### TagController 
***
A Controller class with endpoints for Tags and methods linking them to the service layer.
### TagNotFoundExeption 
*** 
An exception intended to be triggered when a tag is not found in the database.
### TagRepository 
*** 
Extends JPA repository class.
### TagService 
***
Interface with methods for accessing a database.
### TagServiceImpl 
*** 
Implements the methods in the TagService interface.