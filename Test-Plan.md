### Test Plan
### EDU LEARN
### Last updated: 10/7/2024
#### 1. Introduction
This document outlines the testing strategy for the Edu Learn application, detailing the test cases, test data requirement and test scenarios.

#### 2. Purpose of the Document
The purpose of this test plan is to ensure the application meets functional requirements, verifying that user registration, authentication, course catalog, course dashboard ,course enrollment, and course material access work as expected.

#### 3. Summary of the Goals of the Test Plan
- Validate user registration and login functionalities for both students and instructors.
- Ensure the course catalog, course dashboard and course enrollment processes are functional and intuitive.
- Test the access to course materials (videos, reading content, quizzes and assignments).
- Verify overall system performance and responsiveness.

#### 4. Constraints
- some functionalities are not fully completed it so can not implement the testing

#### 5. References
- [Project Charter Page](https://github.com/s566466div/GDP-Project-EduLearn-03/wiki/Project-Charter-(Iteration-1))  
- [Functional Requirements List (Iteration 2) Page](https://github.com/s566466div/GDP-Project-EduLearn-03/wiki/Functional-Requirements-List-(Iteration-2))  

### 6. Functional Requirements

#### Features to be Tested:
- **User Registration** (students and instructors)
- **User Authentication**
- **Course Catalog Search and Filter**
- **Course Enrollment**
- **Access to Course Materials (videos, reading, quizzes)**
- **Course Dashboard for Navigation**
- **Learning Progress Tracker**

#### Features Not to be Tested:
- **Discussion Forums and Live Chat**: Not yet implemented.
- **Offline Access**: May not be in the current release.
- **Password Recovery via Email**: Postponed for future iterations.

### 7. Approach

#### Required Tools:
- **Unit Testing**: Jest or Mocha for backend functionalities.
- **UI Testing**:  Cypress for testing front-end components.
- **Security Testing**: OWASP ZAP for vulnerability scanning.
- **Performance Testing**: Postman for API load testing.

#### Methods:
- **Unit Testing**: To validate individual components like registration, login.
- **Black Box Testing**: Focus on system behavior without looking at code.
- **UI Testing**: Ensure UI consistency and functionality.
- **Security Testing**: To ensure encryption and access control.

### 8. Test Deliverables

For each functional requirement, testing will include:

- **User Registration:**
  - *Test cases*: Register valid/invalid users, duplicate accounts, missing data.
  - *Pass/Fail Criteria*: Successful registration with valid data, error messages for invalid inputs.

- **User Authentication:**
  - *Test cases*: Correct credentials, incorrect passwords, account lockout.
  - *Pass/Fail Criteria*: Correct credentials grant access, incorrect denies access.

- **Course Catalog Search and Filter:**
  - *Test cases*: Searching by keyword, filtering by category, invalid filters.
  - *Pass/Fail Criteria*: Correct course results displayed based on input.

- **Course Enrollment:**
  - *Test cases*: Enroll in available courses, handle over-enrollment, unenroll scenarios.
  - *Pass/Fail Criteria*: Successful enrollment, user notified of any issues.

- **Course Materials Access:**
  - *Test cases*: Access to video, reading material, assignments.
  - *Pass/Fail Criteria*: Materials display correctly and are downloadable.

- **Course Dashboard:**
  - *Test cases*: Check dashboard for enrolled courses, verify navigation.
  - *Pass/Fail Criteria*: Courses are organized and accessible.

- **Learning Progress Tracker:**
  - *Test cases*: Completed/pending tasks display, percentage calculations.
  - *Pass/Fail Criteria*: Progress updates accurately.

