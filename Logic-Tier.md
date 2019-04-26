![LogicTier](https://user-images.githubusercontent.com/22517451/56064739-e4ea7d00-5d6a-11e9-813d-358d8600ec4c.png)

## Introduction
This part of the wiki will discuss what a logic tier is, and the context of the logic tier in this project. This section will also give a very high level abstract explanation as to how the logic tier in this application works. The implementation of the logic tier is discussed in much greater detail in the [dissertation](https://github.com/4thYearProjectGaryConnellyConorRaftery/Dissertation/blob/master/Dissertation.pdf). This is just a high level overview.

## What is a logic tier?
A logic tier can sometimes be referred to as the application tier. This tier essentially contains all of the business logic and operations that drive the core capabilities of an application. The logic tier is responsible for getting data to and from the database, as well as dealing with requests coming from application clients.

## TheEazyTradesMan's Logic Tier
The logic tier in this application makes use of a few technologies. WildFly is uses as the application server, Java is the core programming language, Hibernate OGM is used to connect with, and query the Mongo database, and Jax-rs is used to expose the data through RESTful endpoints.

### Database Connectivity
![Hibernate](https://user-images.githubusercontent.com/22517451/56066451-b0c58b00-5d6f-11e9-8c8e-00c99b248b7b.png)

Hibernate OGM(Object Grid Mapping), is an API that allows Java applications to connect with and query NoSQL databases. It follows the JPA standards and is extremely intuitive to use for anyone who has used the generic Hibernate before. Hibernate makes use of a "persistence unit" to configure what database/s the java application needs to transact with. 

### Database Querying
Hibernate has it's own syntax for querying the database called HQL(Hibernate Query Language). In order to query data from a Java/Hibernate application, one needs to have a handle on the "Entity Manager". This entity manager is what is in charge of querying the database, as well as mapping java objects to and from the necessary format needed for storage in a particular database. This abstracts the complexities from the developer of manually mapping java objects to and from the format it is stored in the database.

### RESTful Service
![REST](https://user-images.githubusercontent.com/22517451/56066962-4e6d8a00-5d71-11e9-8cf7-27d8c256e8df.gif)

The logic tier is also responsible for exposing access to the data in the database. This is achieved, in this project, through a RESTful service. REST(Representational State Transfer Protocol) is an architectural style that defines how a web client accesses and manipulates data. In this project, Jax-rs is used to create the RESTful service in Java. Jax-rs is simply a java API that provides specs for creating RESTful web services. The implementation of these technologies, and how they all work together is explained in much more detail in the [dissertation](https://github.com/4thYearProjectGaryConnellyConorRaftery/Dissertation/blob/master/Dissertation.pdf) PDF file. To summarise this process, Jax-rs allows the developer to map HTTP methods(GET, PUT, POST, DELETE) to java methods. These methods can take parameters from HTTP headers or from the HTTP requests. These methods can then return HTTP response objects. These methods can be hooked up to the Hibernate methods that have the ability to query the actual database. 