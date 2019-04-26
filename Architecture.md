![Architecture](https://user-images.githubusercontent.com/22517451/56809870-ca190d80-682c-11e9-8b92-a7c0eeced27b.png)

This section will discuss the general architecture of this application. The system architecture can be broken down into three sub-components; the data tier, the logic tier, and the presentation tier. Here, the basic make up of each tier, as well as the technologies used in the development of each tier will be discussed.

## Data Tier:
The data tier is the term used to describe the components of the application that store data. There are two technologies used in this application for data storage. 

### MongoDG
MongoDB is a cross-platform document-oriented database program. Classified as a NoSQL database program, MongoDB uses JSON-like documents with schemata. In this application, the Mongo database was used to store user and general application data. For a more detailed explanation of this, please refer to the [Data Tier](https://github.com/4thYearProjectGaryConnellyConorRaftery/TheEazyTradesMan/wiki/Data-Tier) wiki page, or read the "Data Tier" section in the "System Design" chapter of the [dissertation](https://github.com/4thYearProjectGaryConnellyConorRaftery/Dissertation/blob/master/Dissertation.pdf).

### Firebase
Firebase is a mobile and wep application platform that is developed and maintained by Google. Firebase also has user authentication services available. In this system, Firebase was used to store user's usernames and passwords. Firebase is then used to authenticate the users when they login or register with an account. To read more about how this process works please refer to the [Data Tier](https://github.com/4thYearProjectGaryConnellyConorRaftery/TheEazyTradesMan/wiki/Data-Tier) section of this wiki, or read the "Firebase" section of the "System Design" chapter in the [dissertation](https://github.com/4thYearProjectGaryConnellyConorRaftery/Dissertation/blob/master/Dissertation.pdf).  

## Logic Tier:
The logic tier, sometimes known as the presentation tier, is the components in the system that deal with the business logic that drive the application. The main technologies that are used to operate this tier are Java, Jax-rs and Hibernate OGM. 

### Java
Java is the programming language used to create the tier. Jax-rs is is a java API that can be used to create RESTful services using the java programming language. 

### Jax-rs
In this application, Jax-rs was is used to expose job, worker, and customer data to application clients through REST endpoints.

### Hibernate OGM
 Hibernate OGM(Object Grid Mapping) is an API that follows JPA(Java Persistence API) standards. In this system, Hibernate OGM is used to transact data to and from the Mongo database and the java application.

 To find out more about how these processes work please refer to the [Logic Tier](https://github.com/4thYearProjectGaryConnellyConorRaftery/TheEazyTradesMan/wiki/Logic-Tier) page of this wiki, or read the "Logic Tier" section of the "System Design" chapter of the [dissertation](https://github.com/4thYearProjectGaryConnellyConorRaftery/Dissertation/blob/master/Dissertation.pdf). To find out more about the technologies that operate these processes please read the "Logic Tier" section of the "Technologies" chapter in the [dissertation](https://github.com/4thYearProjectGaryConnellyConorRaftery/Dissertation/blob/master/Dissertation.pdf).

## Presentation Tier:
The presentation tier is the phrase used to describe the components of the system that the end users interact with. In this application, Angular6 and Bootstrap are the main technologies that make up the presentation tier.

### Angular6
Angular is a popular web application development framework that is also maintained by google. The version of angular used in the development of this project was Angular6. Angular has tools and APIs that make it very easy to interact with REST endpoints, meaning that it was a very useful web-client to the RESTful service that was developed with Java. Angular also provides a nice interface for working with Firebase which made it the ideal client for user authentication. For more information about how this was integrated into the project please take a look at the [Presentation Tier](https://github.com/4thYearProjectGaryConnellyConorRaftery/TheEazyTradesMan/wiki/Presentation-Tier) page of this wiki, or read the "Presentation Tier" section of the "System Design" chapter in the [dissertation](https://github.com/4thYearProjectGaryConnellyConorRaftery/Dissertation/blob/master/Dissertation.pdf).

### Bootstrap
Bootstrap is an open source CSS framework that provides templates for styling dynamic web-applications. Bootstrap was the main tool used to create the ideal look and feel for the project. 

## System Architecture
All of the components summarised above interlace seamlessly with each other to give the appearance of a monolithic system. The Hibernate API on the logic tier is used to query data to and from the Mongo database on the data tier. The Hibernate API then exposes this data to the Jax-rs RESTful endpoints on the logic tier. The Angular6 web-client on the presentation tier then accesses this data on the RESTful endpoints via HTTP requests. The data on the presentation tier is then processed and formatted before being available to the end user for interactions.



