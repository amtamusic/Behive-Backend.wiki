# Technology Stack
`Edited by Andres Toledo 06/12/21`

***

## The initial stages of this application will incorporate the following technologies.

***

## Framework

***

**Spring Boot Framework:** Will be used to build the backend of the application it has been chosen for the following reasons.

1. Simplicity and abstraction built built on top of Spring MVC which allows us to build Restful API's in the fraction of the time compared to other frameworks.

2. **Spring web** provides us with all the tools we need to create a web application, easy configuration.

3. **Spring Security** provides us with the ability to easily secure our endpoints.

4. **Spring Data** abstracts data base connections and maps our POJOS to the selected db.

5. **Spring JPA** will handle querying the database without the need for creating complicated queries.

_https://spring.io/projects/spring-boot_

***

## Database

***

MongoDb: Was selected for this project for it's flexible nature which is perfect for agile development, fast performance, and ease of use when creating data models.

_https://www.mongodb.com/_

***

## Monolithic Application

***

The application will initially be monolithic. Based on how the code base grows and how user experience is affected by the growth, the option to migrate to microservices is there and everything being built is designed with that in mind. 

_https://articles.microservices.com/monolithic-vs-microservices-architecture-5c4848858f59_

***

## Development Methodology

***

Agile Development has been adopted for this project since it will require hotfixes and adding additional functionality based on user experience and system performance to obtain the desired results.

_https://en.wikipedia.org/wiki/Agile_software_development_

***

## Testing


***

Various tools will be used to test code:

1. JUnit and Jacoco: will be used by developers to write unit tests and check code coverage to maintain a code coverage standard of 80% or more.

_https://junit.org/junit5/_

_https://www.eclemma.org/jacoco/_

2. SonarQube will be used to detect code smells and security vulnerabilities so they can be fixed before code even gets deploy into lower environment or tested by QA.

_https://www.sonarqube.org/_

3. Selenium will be used to test UI functionality once backend is finished and front end development is initialized.

_https://www.selenium.dev/_

4. Code Quality checks will be implemented in pipelines and must meet business criteria (not yet defined at time of writing). Pipeline technology still to be determined.(Cloud Foundry,AWS)

***

## **Java Version**

***

The following java version will be used as it is one of the stable versions supported by spring and useful functionalities such as streams that can prove quite useful coming from other java versions.

java version "11.0.11" 2021-04-20 LTS
Java(TM) SE Runtime Environment 18.9 (build 11.0.11+9-LTS-194)
Java HotSpot(TM) 64-Bit Server VM 18.9 (build 11.0.11+9-LTS-194, mixed mode)

_https://www.oracle.com/java/technologies/javase-jdk11-downloads.html_

***

## **Build Automation**

***

The project will be built and all dependencies and plugins will be handled by Apache Maven

_https://maven.apache.org/_

***

## **Logging**

***

Log4j will be used for setting up logs and writing them to a log file.

https://logging.apache.org/log4j/2.x/