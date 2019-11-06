This repository contains the files necessary to run the Ask-An-Expert project backend. The purpose of this wiki is to provide a high-level overview of some of the files contained within this project.


# Dockerfile

The Dockerfile is configured to copy the jar file to its workspace and then execute it when the container is run. Simply run the container after the image is built to deploy the back-end.

# eclipse-java-google-style.xml

XML file that will format the Java files to Google Style standards in Eclipse. Must be added to eclipse.

# Application.yml

Simple configuration file for the application. Includes profile information, server port information, and h2 configuration.

# AskApplication.java

Spring Boot file for running the application.

# AskApplicationTests.java

Mock testing file for the back-end. Provides mock unit tests for various functions within the application.

