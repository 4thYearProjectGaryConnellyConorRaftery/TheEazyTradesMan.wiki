![Presentation](https://user-images.githubusercontent.com/22517451/56069365-a2c93780-5d7a-11e9-8d4b-9c9f18c2cda3.jpg)

## Introduction
This part of the wiki will discuss what a presentation tier is, and the context of the presentation tier in this project. This section will also give a very high level abstract explanation as to how the presentation tier in this application works. The implementation of the presentation tier is discussed in much greater detail in the [dissertation](https://github.com/4thYearProjectGaryConnellyConorRaftery/Dissertation/blob/master/Dissertation.pdf). This is just a high level overview.

## What is a presentation tier?
The presentation tier is the front end layer in the N-tier application and consists of the user interface. The presentation layer typically consists of a graphical user interface and is often accessible through a web browser or web-based application, which displays content and information useful to an end user. This layer typically communicates with the other layers in the system through API calls.

## TheEazyTradesMan's Presentation Tier
Angular 6 was the framework used to develop the presentation layer of this project. Angular is a front-end web development framework developed and maintained by Google.

![Angular6](https://user-images.githubusercontent.com/22517451/56069679-23d4fe80-5d7c-11e9-8532-d382332f0cdc.png)

Angular 6 is a very powerful framework for developing dynamic web applications. Angular's default programming language is Typescript, which is a syntactical super-set of Javascript. Angular also makes use of HTML to structure the various views. Bootstrap and CSS were used to style the application. 

When a user interacts with the application, for example they fill out a form and hit "Submit", that data is passed through the presentation layer, it is then prepared so that it can be sent as a HTTP payload, and then sent via HTTP to the RESTful service to be processed by the logic tier. When the logic tier sends a response back to the presentation layer(also known as a client), the client reads that data and displays data back to the user accordingly. 

The details about how this process is implemented is discussed in great detail in the full [dissertation](https://github.com/4thYearProjectGaryConnellyConorRaftery/Dissertation/blob/master/Dissertation.pdf). 