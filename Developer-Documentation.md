To write a developer-friendly setup and documentation for the Edu Learn Project, Here is the step-by-step guidance

**Tools and Services Used**<br>
<br>
**Node.js & npm**: For managing packages and running scripts related to the frontend and backend.<br>
**React**: For developing the frontend UI.<br>
**Spring Boot**: As the backend framework handling REST API requests and business logic.<br>
**SQL Database**: For storing user and course-related data.<br>
**Playwright**: A testing framework used for end-to-end testing of the user interface and interactions.<br>
<br>
**Directions to set up a development environment**<br><br>
**Prerequisites**<br>
Node.js (version 14 or later) and npm<br>
Java Development Kit (JDK) (version 11 or later) for Spring Boot<br>
SQL Database (MySQL or PostgreSQL)<br>
IDE (like : Visual Studio Code)<br>
Playwright installed globally for testing<br><br>

**Steps for setting up the development environment**<br>
1) Clone the Repository in local<br>
2) Setting up the front end code (React)<br>
3) Configure the environment variables by creating .env file and adding the API URL where frontend will get connected to backend API
4) Install all the dependencies by running the below commands<br>
        **npm install -g npm@10.7.0**<br>
        **npm install**<br>
        **npm run start**<br>
5) Setting up the backend code(Springboot).<br>
6) Install and configure the SQL database credentials in the application.properties file, which is located in the backend directory(src/main/resources).<br>
7) Perform the End to End Tests by using Playwright in the frondend<br>
Install the playwright :<br>
**npx playwright install**<br>
Perform the testing:<br>
**npx playwright test**<br>

**Directions to Run the Code for Testing**<br>
-->Start the Backend server by running the java file<br>
-->Backend Server will start running at **http://localhost:5050/**<br>
-->Start the frond end server by using the command<br>
           **npm run start**<br>
-->Frond end server will start running at **http://localhost:3000/**<br>
-->End-to-End Tests using Playwright:<br>
       **npx playwright test**

**To support third-party services and optional features like video streaming, provide guidance on modifying environment configurations so developers can substitute their own credentials and API endpoints. We need to**<br>
Add Environment Variables for Third-Party Services : Open the application.properties file in the backend’s src/main/resources directory.<br>
Set up the System environment variables<br>
Update the Service Classes to use the environment variables.<br>



