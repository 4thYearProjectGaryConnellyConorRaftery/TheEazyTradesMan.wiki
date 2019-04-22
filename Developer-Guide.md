![DeveloperGuide](https://user-images.githubusercontent.com/22517451/56504054-3d5e0f00-650f-11e9-9f9b-c998ad3fa1fa.jpg)

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

## Tools
The tools you need to to have on your device before downloading this project are as follows:

* Java 8 - [JDK8](https://www.oracle.com/technetwork/java/javaee/downloads/jdk8-downloads-2133151.html). 
* Maven - [Apache Maven](https://maven.apache.org/).
* MongoDB - [Mongo](https://www.mongodb.com/download-center).
* Eclipse IDE - [Eclipse](https://www.eclipse.org/downloads/).
* Visual Studio Code - [Code](https://code.visualstudio.com/docs/setup/windows).
* Angular6 - [Angular](https://angular.io/).
* Angular CLI - [CLI](https://cli.angular.io/).


## Project Download
Download the project from github by navigating to the [repository](https://github.com/4thYearProjectGaryConnellyConorRaftery/TheEazyTradesMan) and clicking "Download ZIP".

![Download](https://user-images.githubusercontent.com/22517451/56504820-b2cadf00-6511-11e9-8abd-09bf42ac03d0.PNG)

## Project Dependencies
Before this project can be run, it first needs to import all of the dependencies the project uses. 

### Back-end Dependencies
To import all of the necessary dependencies for the project back-end, you need to navigate to the "ProjectBackEnd" folder of the repository. Once there, you need to right click anywhere in that directory, and click "Git Bash Here".

![GitBash](https://user-images.githubusercontent.com/22517451/56505262-1acdf500-6513-11e9-9c56-a4d7b6b8a236.PNG)


This will open up the git command prompt. If you do not have git on your system, simply navigate to this directory using the default cmd.
From here, you just need to type "mvn clean install". This will download and install all of the maven dependencies this project requires for the back-end.

### Front-end Dependencies

To download and install the dependencies needed by the project front end, you only need navigate to the "ProjectFrontEnd" folder in a command console, and type "npm install". This will install any angular dependencies the project's front-end requires.

After this, you should have all of the required dependencies on your system to run this application locally.


