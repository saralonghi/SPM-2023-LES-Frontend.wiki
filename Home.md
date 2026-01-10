Welcome to the SPM-2023-LES-Frontend wiki!
## SPM-2023-LES-Frontend : Install and Run 
 
1. Install NodeJS, following the instructions written here:  https://nodejs.org/en/download/package-manager

2. Clone the repository:  `git clone https://github.com/FabrizioFornari/SPM-2023-LES-Frontend.git` 

3. Install Angular:  `npm install -g @angular/cli@17`

4. Run the project: `ng serve`



## SPM-2023-LES-Frontend : How to run the project with Docker 
At the moment the image for our project is not published on DockerHub, so the ways to use the project with Docker can be summarized in these steps: 

1. Clone the repository:  `git clone https://github.com/FabrizioFornari/SPM-2023-LES-Frontend.git`

2. Move to the root directory:  `cd .\SPM-2023-LES-Frontend\ `

3. Build the image and run the container:  `docker build -t spm-frontend .`  `docker run -d -p 4200:4200 spm-frontend`

In this way it is possible to run the frontend, but it was developed a dockerCompose file for build and run the all project which include frontend, [backend](https://github.com/FabrizioFornari/SPM-2023-LES-Backend.git) and a database to manage persistence.

***

## SPM-2023-LES-Backend : Install and Run 
1. Install Java Development Kit : https://www.oracle.com/java/technologies/downloads/ \
Install Apache Maven : https://maven.apache.org/download.cgi

2. Clone the repository:  `git clone https://github.com/FabrizioFornari/SPM-2023-LES-Backend.git`

3. Modify the _application.properties_ file adding details of your database: 
```
spring.datasource.url=jdbc:mysql://localhost:xxxx/yourdatabase
spring.datasource.username=youruser
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
 ```
Substitute the _xxxx_ with the correct port.

3. Move to the root directory:  `cd .\SPM-2023-LES-Backend\`

4. Build the project : `mvn clean install`

5. Run the application : `mvn spring-boot:run`

6. Once you start the application, you can access it through your browser at the default URL, usually: `http://localhost:8080`




## SPM-2023-LES-Backend: How to run the project with Docker 

1. Clone the repository:  `git clone https://github.com/FabrizioFornari/SPM-2023-LES-Backend.git`
2. Move to the root directory:  `cd .\SPM-2023-LES-Backend\`
3. Build the image and run the container:  `docker build -t spm-backend .`  `docker run -d -p 9091:9091 spm-backend`

Obviously when we run the backend with Docker we also need to take into account the database for proper operation. 
The project uses a sql database, the file in question is located in the _Repository_ folder of the [SPM-2023-LES-Backend](https://github.com/FabrizioFornari/SPM-2023-LES-Backend) project, and it too has a docker file that must be started in the following way: 

1. Clone the repository:  `git clone https://github.com/FabrizioFornari/SPM-2023-LES-Backend.git`
2. Move to the root directory:  `cd .\SPM-2023-LES-Backend\Repository `
3. Build the image and run the container:  `docker build -t spm-repository .`  `docker run -d -p 3306:3306 spm-repository`

***

##  Docker Compose
After cloning the frontend and backend and making sure we have both projects in the same folder that we might call _SPM_ , open the terminal and run the following command:  `docker-compose -p SPM up -d` \
At this point we go to the address where the forntend is running to see our application. In this case we will be located at this address: http://localhost:4200