Welcome to the EE461L_Project wiki!

Features
User Management:
Login/ Register feature (email, google, password)
List: “projects”
Project name, description, id
“Join” other peoples projects & join your own
List of resources checked out
Allow them to check resources back in

Resource Management:
The capacity of resources, available, request to rent
Later check-in resources by the user

Database:
MongoDB
Store user info
User_id, password, email
Project info
Link to creator
List of users that joined
List of resources

Backend (Flask Python):
Will contain api for database
Secure password and data


Project Plan:

The first step in our plan is to finalize our plans and develop a rough idea of what is to come. We plan on finishing this step on or before the 7th of February. This is where we will develop the structure that will be followed for the rest of the semester, including but not limited to the initial GitHub stories, a rough sketch of the application, and any initial questions we have. This is also where we plan on creating a general schedule and determine member roles.

Following finalizing our plans, we will begin to develop a more strict understanding of our web app. This includes creating user stories, a high-level sketch of the web application, and developing the backend and database to support the web application. Our plan has us beginning this step of the project on February 8th.

After we finish the basic realization of our project, we will start to connect the parts of the project together. We will start by connecting the frontend to the backend. Then we will connect the backend to our database to create our API. 

After finalizing the structure of our project, we will continue by realizing the features, including add the billing feature, retrieve data from datasets, realize user login and registration, allow users to create and join projects, and add models in the backend. 

Our final step is to finish up the website by hosting it on the cloud, testing it thoroughly, and adding documentation. This will tie up any loose ends in the project and ensure that the project is completed to the assignment specifications.

Tools and Approach

For our frontend, we plan on using React.js for the structure and Bootstrap for the CSS/styling.
For our backend, we plan on using Python and Flask.
For our database, we will be using MongoDB.
Lastly, it will be hosted on Google Cloud.

User Stories

Define structure for website: creating pages
Structure for profile page
Structure for projects page
Structure for project details page
Structure for login page
Structure for signin page
Structure for home page
Add links between pages
Set up Database
Somehow get the data for hardware sets and userID/password (hard coded at first, moved to mongoDB later on)
Research how to retrieve data from mongoDB using python
Create dataset in mongoDB
Create different sets for hardware and userID/password (if possible)
Implement ways for the program to echo back the data from the database when retrieved
Set up Backend
Choose encryption method 
Define data models 
Host app on Cloud
Research Google Clouds
Research requirements  for hosting
Initial hosting for backend
Initial hosting for database
Initial hosting for frontend
Connect frontend to backend
Connect backend to database
Test access from a non-local machine
Create link and share
Set up API Structure
Set up create user account call
Set up login user account call
Set up user renting(?) hardware call 
Set up send billing call 
Set up get user account information call (i.e projects, rented hardware, etc)




Hardware resources are stored in the database. API created for app to 
access this information from the database. (Vina) 


User information (account and project) that you have 
collected and stored in your database is accessible from your app. 
No hard coded data on pages. (Gwen)

App is hosted on the cloud and accessible to TAs/instructor via an URL (Andy)

App can retrieve data from datasets (Travis)

![](https://ibb.co/YhF6hjc)
