**Tools and Services Used**<br>
<br>
**Node.js & npm**: For managing packages and running scripts related to the frontend and backend.<br>
**React**: For developing the frontend UI.<br>
**Spring Boot**: As the backend framework handling REST API requests and business logic.<br>
**SQL Database**: For storing user and course-related data.<br>
**Playwright**: For end-to-end testing of the user interface and interactions.<br>
<br>
**Directions to set up a development environment**<br><br>
**Prerequisites**<br>
Node.js (version 14 or later) and npm<br>
Java Development Kit (JDK) (version 11 or later) for Spring Boot<br>
SQL Database (MySQL or PostgreSQL)<br>
IDE (like example : Visual Studio Code, IntelliJ, Eclipse)<br>
Playwright installed globally for testing<br><br>

**Steps for setting up the development environment**<br>
1) Clone the Repository in local<br>
2) Setting up the front end code (React)<br>
3) Install all the dependencies
4) Start the local server. <br>
5) Setting up the backend code(Springboot).
6) Install all the dependencies.<br>
        npm install -g npm@10.7.0<br>
        npm install<br>
        npm run start<br>
7) Install and configure the sql database
8) Run the spring boot application.
9) **Performing End to End Tests by using Playwright in the frondend**<br>
Install the playwright : npx playwright install<br>
Perform the testing: npx playwright test

**Any Configuration Changes for New Developers**<br>
1) Updating the application.properties file with their SQL database credentials.<br>
2) For any optional features like video streaming, developers should configure service keys or API endpoints in relevant service classes in Spring Boot or environment variables.



