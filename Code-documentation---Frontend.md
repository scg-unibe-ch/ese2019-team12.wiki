# Frontend

The following document documents our frontend code. We will go through the different pages and explain its features, pointing out certain techniques we used and things to keep in mind of when looking at the actual code. 

We will go through the app in a linear fashion, moving from page to page following the logical structure of a user session.

### General information beforehand

The frontend code of our app is written in TypeScript, HTML and SCSS, using the Angular 8 and Ionic 4 framework. It is a Single-Page-Application. The reader is advised to at least have a basic understanding of how those frameworks work, since we will not explain the general features of said frameworks.

## Walkthrough

The user starts the app through executing the commands **"ionic serve"** in the app's frontend folder and **"npm start"** in the app's backend folder (please see the readme for detailed instructions).

Once the app is loaded, the user will be redirected to the **Explore Page**.

### Navigation

The user will be able to navigate our app by using the togglable side menu on the right. According to if they are a registered user and are logged in, the accessible sites in the menu will change. We accomplished this distinction by using session tokens and an Auth Guard that will only route the user to a requested site if they possess the correct credentials to enter said side. 

As an example, only registered users who are logged in can enter the Event-Creator-Site or the Service-Creator-Site to add their own events and services.

### Explore Page

The Explore Page is the default page that the user will be routed to at the initialisation of the session and in case of invocation of invalid URL paths.

This Ionic page is the main site where the user can browse the different services offered by other users. If the user is not logged in, they only have the possibility to click on the service cards and thereby viewing the details, but they cannot add them to one of their events. They can view the profile pages of different service providers by clicking on their username in the service card, where they will see the services this user provides as well as some general information about them, but they will not be able to contact them via email or view any form of contact information.

Our app is intended for users who are registered and logged in, which is why this public access session is quite restrictive and doesn't allow the user to do more than browse different services.

If the user would like to access more features of our app, they will have to register and/or login via our **Register Page** and **Login Page**.

### Login Page and Register Page

These Ionic pages serve as entry point into our app. As should be quite clear, registered members who want to login will use the Login Page, while new users will use the Register page. Both pages are accessible via the shared menu item **Login or Register** in the side menu.

#### Register Page

The Register page allows new users to access our app and be recorded in our system. The user will be urged to enter certain data about their person, namely their first name, their last name, a username, their email and a password.

Through the use of different input validators both custom-created or provided by Ionic, the user input is checked and once it is deemed valid, the user can press the Register button to officially register on our app.

#### Login Page

The Login page allows registered users to re-enter our site and their profile. They will be asked to enter their username and password, and if their input is correct, i.e. if their login data do exist in our database and are correct, they will be granted access to their profile. If not, they will be informed accordingly.



Once the user is  registered and/or logged in, they will be redirected to the Explore page, this time with the features specified in the Explore page section above enabled. From here, they can visit their **Profile Page**.

### Profile Page

The profile page displays information about its user. It shows the full name, a short bio and 
