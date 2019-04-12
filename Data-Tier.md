![DataTier](https://user-images.githubusercontent.com/22517451/56063212-92a75d00-5d66-11e9-8c2e-39928846d330.jpg)


## Introduction

This part of the wiki will discuss what a data tier is, and the context of the data tier in this project. This section will also give a very high level abstract explanation as to how the data tier  in this application works.

## What is a data tier?
A data tier is a catch-all  phrase  used  to  describe  any  mechanism  usedto allow for the storage and manipulation of data in the application.  More often than not, these mechanisms are databases. On an enterprise application, the data tier would be configured with network storage and a cluster database. Typically standby system or database is maintained and kept ready in case the primary data server/s goes down.

## TheEazyTradesMan's Data Tier
The data tier in this application is spread across two different databases, each with a specific purpose. These databases are a Mongo database, and Firebase.

### Mongo Database
![Mongo](https://user-images.githubusercontent.com/22517451/56063691-e9f9fd00-5d67-11e9-87fe-0b3845150200.png)


### Firebase