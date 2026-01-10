## Structure and Technologies

The project consists of three main parts: the frontend, the backend, and the database.

The frontend was developed as an [ _Angular_ ](https://angular.dev) project and uses [ _Node js_ ](https://nodejs.org/en) as the execution environment.  This way commands such as npm start, npm build can be executed to run the project. The logic of the various components is outlined by the _typescript_ code while the formatting and styling of the _html_ documents are defined by the _css_ language. 
Communication between frontend and backend is handled by Angular, which connects to the backend via RESTful APIs to retrieve and send data. 

The building of the backend is more complicated, it is a [ _Spring Boot_ ](https://docs.spring.io/spring-boot) project built using [ _Maven_ ](https://maven.apache.org) which is a tool for used precisely to facilitate the build and run process.
The backend communicates with a mysql database and generates calls to the frontend. The interaction between the backend and the database is through the use of a [ _Spring Boot Data JPA_ ](https://docs.spring.io/spring-boot/reference/data/sql.html) data access framework, while calls with the frontend are handled in a RESTful manner through [ _Spring Boot Web_ ](https://docs.spring.io/spring-boot/reference/web/index.html).
Two other frameworks worth mentioning are: [ _Spring Boot Starter Mail_ ](https://docs.spring.io/spring-boot/reference/io/email.html), used for the application to send emails, and [ _Spring Boot Starter Security_ ](https://docs.spring.io/spring-boot/reference/web/spring-security.html#web.security.spring-mvc) for the integration of application-level security, such as authentication and authorization. 

### Test
The application was tested in with unit tests and selenium tests.
Unit tests were used to verify the calls and the correct operation of the methods used.
Selenium tests are end-to-end or functional tests. They are used to verify the functioning of the entire flow of a web application from the end user's point of view, simulating browser interaction. These tests cover the entire path of the application, from the frontend to the backend, ensuring that the various components work together properly to deliver the intended functionality.

***

## SPM-2023-LES-Repository
Project persistence is managed using a database described by an SQL dump file; the following tables are created in this file: 
| Table          | Description                                             | 
|     :---:      |     :---                                                | 
| Admin          | Contains information about the system administrators    | 
| Image          | Stores data about uploaded images                       | 
| News           | Stores published news articles                          | 
| Newsletter     | Manages newsletters sent to users                       | 
| Producer       | Contains information about registered producers         | 
| Subscribe      | Manages user subscriptions to newsletters               | 
| Token Recovery | It is used for password recovery                        | 

***

## SPM-2023-LES-Backend

### Config
The _config_ folder handles everything related to project authentication and security. It is composed by three classes, the first intercepts each HTTP request, checks for the presence of a JWT token, and extracts the user's email from the token. If the token is valid, it authenticates the user and sets the security context and finally passes the request to the next filter.
This filter is essential for handling JWT-based user authentication in a Spring Boot application. The other two classes provide a
Comprehensive security for authentication and authorization via specific roles. They also handle cross-origin requests (CORS), allowing greater flexibility in front-end development. There is another folder related to the managemente of the security which is  _jwt_ which contains services related to the authentication.

### Model 
In the _models_ folder we can find its subfolders _entities_ and _type_ . \
The _entities_ folder contains classes that describes all the entities of the system. Through the @Entity annotation these classes describe the tables in the database and specify all their attributes .\
While in the _type_ subfolder there are enumerations which are used to describe the roles of users (admin or producer), the status of producers and newsletters (accepted, pending, removed) , the types of images used (logo, cover, profile).

### Repository
Within the _repository_ folder we find interfaces that define methods for managing entities. \
For example, it provides methods for searching the database for entities based on specific criteria, facilitating interaction with the data in an efficient and modular way.

### Service 
The classes found within the _service_ folder act as intermediaries between the controller, which handles user requests and the repositories, which interact with the database. \
It encapsulates the business logic for managing administrators, producers, newsletters, etc., ensuring that operations are performed correctly and securely. 


### Controller
Within the _controller_ folder we can find three springboot REST controllers _AdminController_, _ProducerController_, _UserController_ . 
Each of these classes has as its main purpose to define the logic and functions that are associated with the various actors that interact with our system. 
In the _AdminController_ each endpoint performs operations such as creation, approval, rejection and deletion, both for producers and content (news and newsletters). The other two classes behave similarly each presenting methods that go to define the various actions that the user can perform. 
The _ProducerController_ will provide endpoints for newsletter creation, and for managing profile data.

***


## SPM-2023-LES-Frontend

Regarding the structure of the frontend it is mainly composed of models, services and various components . 
The model describes the various entities such as admin, producer, newsletter with all their attributes. 

### Services 
Services, contain shared logic, such as HTTP calls to backend, data management, authentication, or other business operations.
In this application there are 5 services: one for managing the two dashboards , one for managing login and logout requests, another service for news collection, and two for managing the display of producers and their details.

### Components
Let us now discuss the main components: home, authentication components, password recovery components, producer display, news display, dashboard-admin components , dashboard-producer components .

The _homepage_ of the application is the home page that is loaded when you first access it. From here you can navigate to various views including the _about-us_ component where we can find an accurate description of the association.

Among _authentication components_ we find the login/logout and registration for admins and producers also components have been created for the recovery of lost credentials. 

Also through the homepage without the need for authentication it is possible to access the display of all the _news_ and _profiles_ of the producers who are part of the association.


One of the most important components is the _admin-dashboard_ , it specifies all the actions that the admin can perform within the platform. 
For example some of these functions are: accept and reject the pending registration of a producer, approve or  reject a newsLetter proposed by a producer, create news to publish in the news section. Moreover the admin has access to all the newsletter and producer's subscription histories in his the dedicated area.

Through the _producer-dashboard_ components, the producer is able to create newsletters that will be sent to those who are subscribed. He can access his personal profile, add a logo, change his profile images, and add a list of products that he wants to publicize.

