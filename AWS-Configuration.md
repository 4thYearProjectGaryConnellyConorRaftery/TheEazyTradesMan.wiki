![cloud](https://user-images.githubusercontent.com/22517451/56753883-81594a00-6783-11e9-8496-e1dce0fc9585.jpg)

This section of the Wiki will look at the basics of how the AWS remote desktop was configured to host the application. 

## The AWS account
The first thing that was needed was an aws account. This was very easily achieved by navigating to this [Amazon](https://aws.amazon.com/ec2/) website and following the simple instructions. 

## The Remote Desktop

A remote desktop is a piece of software or operating system, that allows allows a personal computer's desktop to be run remotely on one device, while being displayed on a separate client device. This allows users to connect and interact with the remote computer as if it were local. EC2 offers such a service. The users can upload files and folders onto an EC2 instance and run software programs if they so wish. 

## Configuration
![AWSconfig](https://user-images.githubusercontent.com/22517451/56759690-74dbee00-6791-11e9-9023-999d6409691f.jpg)

When the project packages were uploaded to the virtual machine, they couldn't be run straight away without first doing some configuration. The first thing that was done, was the firewall had to be considered to allow HTTP requests and responses to the server. This was necessary as without this configuration, users could not access the web application remotely. This configuration simply involved editing the inbound and outbound rules on the AWS instance.

![Firewall](https://user-images.githubusercontent.com/22517451/56760817-e452dd00-6793-11e9-9557-bac90c04d736.png)

These rules were initially just configured for port 4200, because that is the port that the angular web server is running on. Later on, these same rules needed to be configured for port 8080. This was to allow API calls to be made to the Jax-rs RESTful service. 

## Version Control
With all of these configurations working, the development team could now start hosting the application publicly. Whenever there was a change that needed to be pushed to the AWS server, the change was first pushed from the developers local machine to Github. When all of the changes were pushed, they were pulled down to a staging area on the AWS instance. Automated tests were ran against the new changes here to ensure that no unexpected bugs had crept in. If the tests passed, then the actual project running on the public port was updated. 

![Control](https://user-images.githubusercontent.com/22517451/56761684-e28a1900-6795-11e9-858a-8505d8374393.png)

