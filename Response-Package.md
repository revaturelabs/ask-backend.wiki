The Response package provides the model for reponses and endpoints for accessing them as well as the methods for adding them to a database. It consists of:

### Response class
***
Holds the information about a response to a question. It holds the id of the responder, it's title and body, as well as it's creation date.

### ResponseConflictException
***
A runtime exception that gets thrown in the event there is an exception with updating a response.

### ResponseController
***
The ResponseController is responsible for handling responses to questions. Can return a list of responses, a response by id, and add response to database and update a response. It may also return responses based on categories such as the question ID associated with the response. Responses are in JSON format.

### ResponseDeserializer
***
Overridden deserialize method.
Currently, the deserializer does not explicitly require any fields be passed in to be recognized as a valid JSON, so any arbitrary JSON passed in will be treated as a response JSON. This is beneficial in the event that a front-end application wants to send a response object without knowing all necessary details (e.g. the automatically generated ID of the response).

### ResponseNotFoundException
***
An exception that's thrown in the event that a response hasn't been found.

### ResponseRepository
***
 A JPA repository for Questions. It has the default methods of a JpaRepository.

### ResponseService
***
An interface for the response service methods.

### ResponseServiceImpl
***
Service class for managing responses. It contains methods for finding all responses, finding a response by id, creating a response, and updating.