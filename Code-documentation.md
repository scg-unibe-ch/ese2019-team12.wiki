# Frontend

The following document documents our frontend code. We will go through the different pages and explain its features, pointing out certain techniques we used and things to keep in mind of when looking at the actual code. 

We will go through the app in a linear fashion, moving from page to page following the logical structure of a user session.

### General information beforehand

The frontend code of our app is written in TypeScript, HTML and SCSS, using the Angular 8 and Ionic 4 framework. It is a Single-Page-Application. The reader is advised to at least have a basic understanding of how those frameworks work, since we will not explain the general features of said frameworks.

### Main idea

As is stated in the readme, the main goal of our app is to connect providers of certain event services such as catering, cleaning etc. with potential clients. We accomplish this by allowing clients and service providers alike to register on our app where they have their profile with contact information as well as the possibility to add **Services** and **Events**.

#### Services

Services are event services such as cleaning, catering etc. that are provided by the provider's side of our user base. They are publicly displayed on the explore page and can be viewed and searched for by all users. They hold information about what the service is, who provides it and how much it costs.

#### Events

Events are events that are created by the client's side of our user base. They are private and can only be viewed by the user that created them. They hold information about what the event is, when it takes place and, most importantly, what services the user decided to associate them with. The user has the possibility to add any service to the event's service list. 

Events serve mainly as organisational structures for the clients and hold no special function. As stated above, the most important feature of them is that they can hold a list of services that the user added.

#### Contact

Clients and service providers can get into contact with each other via email. The email addresses can be viewed and accessed via the email button on the profile page.

## Walkthrough

The user starts the app through executing the commands **"ionic serve"** in the app's frontend folder and **"npm start"** in the app's backend folder (please see the readme for detailed instructions).

Once the app is loaded, the user will be redirected to the **Explore Page**.

### Navigation

The user will be able to navigate our app by using the togglable side menu on the right. According to if they are a registered user and are logged in, the accessible sites in the menu will change. We accomplished this distinction by using session tokens and an Auth Guard that will only route the user to a requested site if they possess the correct credentials to enter said side. 

As an example, only registered users who are logged in can enter the Event-Creator-Site or the Service-Creator-Site to add their own events and services.

### Explore Page

The Explore Page is the default page that the user will be routed to at the initialisation of the session and in case of invocation of invalid URL paths.

This Ionic page is the main site where the user can browse the different services offered by other users. They can also search for specific services by using the search bar where they can either search by name or by tags, or by both. It is also possible to search for services by clicking certain tags on the service cards directly.

If the user is not logged in, they only have the possibility to click on the service cards and thereby viewing the details, but they cannot add them to one of their events. They can view the profile pages of different service providers by clicking on their username in the service card, where they will see the services this user provides as well as some general information about them, but they will not be able to contact them via email or view any form of contact information.

Our app is intended for users who are registered and logged in, which is why this public access session is quite restrictive and doesn't allow the user to do more than browse different services.

If the user would like to access more features of our app, they will have to register and/or login via our **Register Page** and **Login Page**.

### Login Page and Register Page

These Ionic pages serve as entry point into our app. As should be quite clear, registered members who want to login will use the Login Page, while new users will use the Register page. Both pages are accessible via the shared menu item Login or Register in the side menu.

#### Register Page

The Register page allows new users to access our app and be recorded in our system. The user will be urged to enter certain data about their person, namely their first name, their last name, a username, their email and a password.

Through the use of different input validators both custom-created or provided by Ionic, the user input is checked and once it is deemed valid, the user can press the Register button to officially register on our app.

#### Login Page

The Login page allows registered users to re-enter our site and their profile. They will be asked to enter their username and password, and if their input is correct, i.e. if their login data do exist in our database and are correct, they will be granted access to their profile. If not, they will be informed accordingly.



Once the user is  registered and/or logged in, they will be redirected to the Explore page, this time with the features specified in the Explore page section above enabled. From here, they can visit their **Profile Page**.

### Profile Page

The profile page displays information about its user. It shows the full name, the username, the profile picture, a short bio and the services that they offer. These services can be clicked and the user will be taken to the **Service Page**.

If the user is logged in and is viewing the profile page of another user/service provider, they will also see a button that allows them to contact the person via mail.

If the user views their own profile page, they will in addition to the data mentioned above see their own events listed. These events are private and only visible to the owner themselves. Furthermore, there is an Edit-Button that allows them to change their personal information. If they have services and/or events, they can click on them and will respectively be routed to the service's **Service Page** or the events **Event Page**. Alternatively, they can click on the "Add Service" or "Add Event" buttons that will take them to the Service-**Creator-Page** or **Event-Creator-Page**.

### Service Page

This Ionic page holds all the information on a certain event. It can be accessed by either clicking on a service card on the **Explore page**, or by clicking on a service card from a **Profile page**.

If the service is one of the user's own services, they will see an "Edit" and "Delete" button that allow them to do the according actions. If the user has toggled the edit mode, they are able to save their changes and leave it through clicking the newly appeared "Save" button.

If the service provided by a different user, the user will instead see an "Add to new Event" and/ or "Add to existing Event" button, depending if they have already created an event themselves. By clicking on the "Add to new Event"- button, the user will be redirected to the **Event-Creator-Page**, where they can create a new event that will automatically add the service in question to its service list. Upon creation, the user will be notified that they created a new event that is holding said service, and will be routed to its **Event page** subsequently. 

By clicking on the "Add to existing event"-button, the user will be notified that they added the service to their event and will be routed to its **Event page**.

### Event Page

This Ionic page holds all the information about a certain event. Each user can only access their own events, where they will be given the choice to edit or delete it. This is done by clicking the "Edit"-button and subsequently editing the general information (name, description, date) and/or deleting the associated services. Furthermore, the whole event can be deleted by clicking the newly appeared "Delete" button.

### Service-Creator-Page

This Ionic page allows the user to create a new service. They will be asked to enter a name, a description, tags by which the service can be searched for, a price and an (optimal) picture. Once they have entered the data and the input is deemed valid, they will be routed back to their **Profile Page**, where their new service will appear in the list. The service will also subsequently appear on the **Explore page** and can be searched for via the name and the specified tags.

### Event-Creator-Page

This Ionic page allows the user to create a new event. They will be asked to enter a name, a description, and a date.

If the user accessed the Event-Creator-Page by clicking on the "Add to new Event"-button on a service card, said service will be automatically added to the new event upon its creation, and the user will be notified. If the Event-Creator page is accessed either through the side menu or via the **Profile page**, no such notification will pop up, since the user has not added a service. In either case, the user will be redirected to the **Event page** of the newly created event.

### Admin Page

This Ionic page is only visible to admins. It can be accessed via the side menu. Since we have not specified any roles or functions that are specific to admins only, this page does not serve much purpose.

### Logout

To log out of the app, the user can click on the corresponding item in the side menu. They will be redirected to the **Explore page**, their session terminated and the menu only showing the pages available to public users (the **Explore page**, the **Login and Register Page**).



## Backend
The documentation of the backend code can be found at backend/Documentation.
You can view it by opening the index.html file with your browser.

