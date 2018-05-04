The University at Buffalo (UB) Pilots Association web application is a web app that was created in order to simplify and lift the work load from the e-board of the UB Pilots Association Club. 


# **Technologies Used:**
## _**Backend**_
* NodeJS (node) https://nodejs.org/en/docs/
* ExpressJS (server) https://expressjs.com/
* MongoDB (database) https://docs.mongodb.com/manual/
* Mongoose (mongodb orm) http://mongoosejs.com/docs/api.html
* Jest (test runner)
Babel (transpiler from ES6 to ES5) https://babeljs.io/docs/usage/cli/
Gulp (automation runner) https://gulpjs.org/
## _**Frontend**_
* Angular 5 https://angular.io/docs
* Angular Material CSS Library https://material.angular.io/


# _**How to Run and Build the application on your local machine:**_

**1:**

* Download and install nodejs from https://nodejs.org/en/download/
* After installing nodejs, you will now have node package manager (npm)

**2:**

* Download and install MongoDB from https://www.mongodb.com/download-center#atlas
* After installation, you will be able to use the command
```mongod```


**3:**

* On your local machine open your command line (Windows) or Terminal (Mac OS), navigate to the directory that you want this project located in. 
* Once in your preferred directory, enter 
```git clone https://github.com/amavumkal/ubpilots.git```

* When the project is cloned, navigate to its folder using
```cd ubpilots```

**4: Installing and running the frontend**

* Once you are in the ubpilots folder, open a new terminal window with ```command t``` on mac or ```control t``` on windows. This will open a new tab in your terminal already in the ubpilots folder.

* On the newly opened tab, navigate to the frontend folder using 
```cd frontend/```

* Once in the frontend directory, use the command
```npm install```. This will install all necessary packages for the project.
* When that is complete, use the command 
```npm run build``` followed by ```npm run start```
* The frontend is now installed and running. Open a web browser and head over to ```localhost::4200```



**5: Installing and running the backend**
* To get the backend running, simply go back to the original tab you created in your terminal.
* Once in that tab, use the command
```cd backend/``` to get to the backend directory.

* In the backend directory, we're going to need a new tab for running ```mongodb```. Use the command
```command t``` on mac or ```control t``` on windows. The new tab should already be in the backend directory.

* In the new tab, use command 
```sudo mongod``` on mac or ```mongod``` on windows. This will get mongoDB running.

* Go back to the old tab in the backend directory and use the command 
```npm install```
Once that is done, use the command ```npm run build``` followed then ```npm run start```. The backend of the project should now be working.

**By following these steps, you will now be able to use the project in it's entirety.**

# **Base Code Structure:**
When cloning ubpilots, you will receive a folder with two subfolders called "frontend" and "backend".

## **Backend Folder:**

_**dist**_ contains Javascript ES5 code that was transpiled from our ES6 code when we used the command ```npm run build```

_**src**_ contains:

```logbook``` - Contains logbook schema.

```login``` - Contains User and Token schema.

```routes``` - Contains subfolders which contain endpoints for the logbook, login, and logbook user form.

```index.js``` - Where index file is rendered and contains login and user logbook form information.

```server.js``` - Where the API server listens to the port you're in.

```cfg.js``` - Configures the port to listen to and database to save information.

```app.js``` - Main file that the backend will run on. 

## **Frontend Folder:**

```node_modules``` - Contains all modules/libraries used for the frontend.

```src``` - Contains subfolders: ```app```, ```assests```.

```app``` - Contains subfolders: ```components```, ```modules```, ```services```. Also contains ```app``` files.

 ```components``` - contains all components used to create the application. For more information about Angular components, please go to https://angular.io/api/core/Component

 ```modules``` - contains dynamic admin page component.

 ```services``` - contains all API services for login, signup, and logbook

 ```app files``` - Main files that the frontend will run on.

 ```assets``` - Contains all images on the website.

 ```package.json``` - Contains all dependencies for the application.