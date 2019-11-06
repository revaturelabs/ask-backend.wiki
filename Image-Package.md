The Image package provides the model for Images and endpoints for accessing them as well as the methods for adding them to a database. It consists of:

### Image class
***
An Image class for use within the database. Contains a relation to a question object, the id of the image in the database, and the bytes for the image.

### ImageConflictException
***
Exception that occurs if there is a conflict when updating an image.

### ImageController
***
Controller class for images.

### ImageNotFoundException
***
Exception that occurs if a requested Image is not found.

### ImageRepository
***
JPA repository for Images. Has default methods of JpaRepository.

### ImageService
***
Service interface for image objects for Ask an Expert

### ImageServiceImpl
***
An implementation of service methods for images for Ask An Expert. Can add and retrieve images. 