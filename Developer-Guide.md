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

## IDEs
There are two IDEs recommended for development with this project, Eclipse IDE and Visual Studio Code. Of course, the IDEs you use will be down to personal preference, but if you also choose to use these IDEs, this is how you set up the project for them.

### Eclipse
This project uses eclipse to edit the project's java back end. To import this part of the project into eclipse, you need to open eclipse to your workspace. You then need to click "File > Import > Existing Maven Projects". You then simply need to browse browse to the project folder and click the "ProjectBackEnd" folder and click finish.

![ImportMaven](https://user-images.githubusercontent.com/22517451/56506337-0e976700-6516-11e9-8196-f13aa6c89960.PNG)

![Open](https://user-images.githubusercontent.com/22517451/56506363-1e16b000-6516-11e9-912a-b65e95aebef6.PNG)

### Visual Studio Code
To open this project in Visual Studio code, you only need to navigate to the "ProjectFrontEnd" folder, right click and select "Open in Visual Studio".

![VS](https://user-images.githubusercontent.com/22517451/56506482-836aa100-6516-11e9-9c49-3d367870d01d.PNG)

## Mongo

In order for this application to be able to do anything, it needs to have a local database to connect to. You need to create a database called todoDB. Once this database is created, you will need to create three collection to store the relevant application data. These collections need to be called Job, Customer and Worker. For information on how to create this database and the associated collections, please reference this free online beginners crash course on Mongo - [Tutorials Point](https://www.tutorialspoint.com/mongodb/).

## Running the Project

This project can be up and running in three simple steps. 

### Starting the Mongo Server

To run the mongo server, you need to navigate to the bin folder inside wherever you have all of your mongo files. Inside the bin folder, navigate to the mongod.exe, and double click the executable. You will know the server has started when it days it is waiting for connections on port 27017. 

![MongoServer](https://user-images.githubusercontent.com/22517451/56507744-2cff6180-651a-11e9-8daa-3962bb3a8c4b.PNG)

### Starting the Java Back-end
To start the java backend's Thorntail server, you need to open a command console in the "ProjectBackeEnd" folder. If you made any changes to the code you will need to do a "mvn clean install". Once this is done you can cd into the "target" directory. Once inside the target directory, type "java - jar demo-thorntail.jar".

![StartBackEnd](https://user-images.githubusercontent.com/22517451/56507723-24a72680-651a-11e9-920c-0ddaa0c2ffdb.PNG)

You will know the server has started when the "Thorntail is Ready" message appears at the bottom of the command window.

![Ready](https://user-images.githubusercontent.com/22517451/56507751-3092e880-651a-11e9-928f-f8b2a4ff3e76.PNG)

### Running the Angular Front-end
To run the Angular front-end, you need only navigate to inside the "ProjectFrontEnd" folder inside a command window, and type "ng serve -o". This will start up the web application in your systems default browser. The "-o" allows you to change the angular code without re-running the angular server as the server will auto-detect any changes made to the source code. 

If you wish to make changes to and edit any of the java code, you will need to restart the Thorntail server in order for those changes to be observed.



 
