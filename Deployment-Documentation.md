
**EduLearn Application Deployment Documentation**

**Group Topic:** EduLearn Web Application  
**Group Number:** Team 03  
**Member Names:**
- Divya Bathala
- Vani Battu
- Sri Latha Yadala
- Lakshmi Manasa Gundala
- Partha Sarathy Boda

---

### Requirements for Deploying the Code

**1. Server Environment**  
- A server that supports both Java (for Spring Boot) and Node.js, such as Render for hosting the EduLearn application.

**2. Java Runtime Environment (JRE)**  
- Ensure the appropriate JRE version is installed for running the Spring Boot backend.

**3. Node.js and npm**  
- Node.js and npm are required for managing frontend dependencies and running the frontend assets.

**4. Database**  
- Set up a database server (e.g., MySQL or any SQL database service compatible with Spring Boot) to store persistent data if your application requires it.

**5. Build Tools**  
- Use **Maven** or **Gradle** for building the Spring Boot backend.
- If required, **Webpack** or similar tools can help build the frontend assets.

**6. Networking**  
- Set up DNS and domain configurations if using a custom domain.
- Configure firewall rules to allow traffic on necessary ports (e.g., port 5050 for Spring Boot).

---

### Steps to Deploy the EduLearn Application on Render

#### Step 1: Set Up Render Account
1. Go to [Render.com](https://render.com) and create an account.
2. Connect Render to your GitHub repository (`GDP-Project-EduLearn-03`).

#### Step 2: Configure Web Service on Render
1. **Create a New Web Service**  
   - Click on **New** > **Web Service** to start the setup.
2. **Service Configuration**  
   - **Service Name**: Enter `EduLearn`.
   - **Branch**: Choose the branch to deploy from (usually `main`).
   - **Environment**: Select "Node" for frontend deployment and configure Java for backend deployment.
   - **Build Command**: For Node.js, use `npm install` to install dependencies.
   - **Start Command**: Use `npm start` or `node <app-file>.js` to start the Node.js frontend and `<your-spring-boot-start-command>` for the backend.
   - **Region**: Choose a region close to your primary user base for optimal performance.

#### Step 3: Deploy the Application
- Click **Create Web Service**. Render will automatically build and deploy the EduLearn application based on the configurations set.

#### Step 4: Access the Application
- After deployment, Render will provide a URL to access the EduLearn application.  
  **EduLearn Application URL**: [https://gdp-project-edulearn-03.onrender.com](https://gdp-project-edulearn-03.onrender.com)

---

### Additional Notes
- **Environment Variables**: Set any required environment variables in Render’s settings, such as API URLs or database connection strings.
- **Automatic Updates**: Changes pushed to the configured branch will automatically trigger a redeployment on Render, ensuring your application stays up-to-date.

