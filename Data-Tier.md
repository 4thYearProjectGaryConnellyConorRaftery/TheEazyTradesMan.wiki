![DataTier](https://user-images.githubusercontent.com/22517451/56063212-92a75d00-5d66-11e9-8c2e-39928846d330.jpg)


## Introduction

This part of the wiki will discuss what a data tier is, and the context of the data tier in this project. This section will also give a very high level abstract explanation as to how the data tier  in this application works. The implementation of the data tier is discussed in much greater detail in the [dissertation](https://github.com/4thYearProjectGaryConnellyConorRaftery/Dissertation/blob/master/Dissertation.pdf). This is just a high level overview.

## What is a data tier?
A data tier is a catch-all  phrase  used  to  describe  any  mechanism  usedto allow for the storage and manipulation of data in the application.  More often than not, these mechanisms are databases. On an enterprise application, the data tier would be configured with network storage and a cluster database. Typically standby system or database is maintained and kept ready in case the primary data server/s goes down.

## TheEazyTradesMan's Data Tier
The data tier in this application is spread across two different databases, each with a specific purpose. These databases are a Mongo database, and Firebase.

### Mongo Database
![Mongo](https://user-images.githubusercontent.com/22517451/56063691-e9f9fd00-5d67-11e9-87fe-0b3845150200.png)

MongoDB is a NoSQL database that uses a JSON like syntax called BSON(Binary-JSON). MongoDB stored data in documents as apposed to related tables with a relational database. This document storage makes MongoDB essential for projects that require flexible scalability. This is because Mongo databases can be sharded across multiple nodes.

In this project, mongo is used to store all of the non-sensitive application data. This data includes jobs that have been posted, worker profile information, customer jobs information etc. This data can easily be queried using Hibernate OGM, which plugs seamlessly into java applications(This will be discussed more in the logic tier section).


### Firebase

![FireBase](https://user-images.githubusercontent.com/22517451/56064138-0c404a80-5d69-11e9-9125-eec60956ba3f.png)

Firebase is used to store sensitive data such as user emails and passwords. Firebase provides very secure data storage. In this application Firebase is used to authenticate users. 


Firebase is also used in this application to provide users a way to log into the app using social media. This is a nice added feature that makes life much easier for users that don't want to keep track of another account or another password.