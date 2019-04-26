![FirebaseConfig](https://user-images.githubusercontent.com/22517451/56763782-19166280-679b-11e9-9844-dd63adc0f804.png)

## What is Firebase?
Firebase is a mobile and web application development platform that was acquired by Google in 2014. As of October 2018, the Firebase platform has 18 products, which are used by 1.5 million apps. Some of the Firebase features are - 
* Firebase Analytics.
* Firebase Cloud Messaging.
* Firebase Authentication.
* Real-time Database.
* Firebase Storage.
* Firebase Hosting.
* Firebase Test lab.

Firebase was used in the development of this application to authenticate users and to store usernames and passwords.

## Configuration
![ConfigFirebase](https://user-images.githubusercontent.com/22517451/56765507-22093300-679f-11e9-9e0b-c8ba8d6bec49.jpg)

In order to begin hooking an application up to Firebase, a Firebase account must be created. This can easily be done by following this [link](https://firebase.google.com/?gclid=CjwKCAjwtYXmBRAOEiwAYsyl3B4qLFJF01aL4RB1A7GIKCPE60RYcGcK5PEkNMU3zPyBF6dUXU7pfRoCJE0QAvD_BwE) and following the easy to use instructions. Once a project has been created on Firebase, it can be configured for the application by clicking the "Add Firebase to your web app" button. This will then present the user with configuration information like the following:

![FirebaseCredentials](https://user-images.githubusercontent.com/22517451/56765881-02263f00-67a0-11e9-9c14-9994cb77115a.PNG)

These credentials can then be added to the application configuration file, in the case of this application it was the 'environment.ts' file located in the angular web-app. 
After this, the user can install the Firebase dependencies into the angular app by doing a "npm install". From here, the development team could begin writing the code that can authenticate users using Firebase. For more information on how these methods work or how they were written, please have a read of the [dissertation](https://github.com/4thYearProjectGaryConnellyConorRaftery/Dissertation/blob/master/Dissertation.pdf) Chapter 4 Section 4.5 Authentication. 






