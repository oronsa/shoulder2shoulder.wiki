#Developers Manual

##Source code
[View the code here](https://github.com/oronsa/shoulder2shoulder). Developed in MEAN Stack.

##License
All the source code is publicly open via Git-Hub, under the authority of the [Azrieli, Jerusalem College of Engineering] (http://www.jce.ac.il/)

#Code access
You can find and download in the code page or by doing Fork

#Project code
The code is managed on 'github' ,involving The MEAN Stack

## Server side

### Utility
contains the functions that were built to provide certain functionality against the server and the DB

Files Included:

1. mongoUtils.js -  database operations functions
2. email.js -  email sending functions
3. authUtils.js - Authentication function with considiration of the user's role actions 
4. clientUtils.js - sending the client answers via http
5. routes folder - authentication.js and database.js routing function
6. app.js - all the application definitions
7. session.js - setting up the user's session, with a verification for each action in the app 

### Environment Variables
* 'config.json' file<br>
COLLECTIONS - naming our objects in the database
ROLES - defining users roles and hierarchy
APP_ETRIES - first page after the session is created, for each user 
PATHS - defining the paths for the app regarding users roles


## User Roles & Hierarchy 

1. guest
2. admin
3. superAdmin

## Compilation & Running
1. Make sure MongoDB server is running
2. use `npm start` to start the server

## Bugs
For bugs you can open an issue through [Issues board](https://github.com/oronsa/shoulder2shoulder/issues)