# Use Cases
#### Use case 1:User Registration
**Goal:** As a new user (Student or Instructor), I want to securely register for an account on the platform.<br>
**Input:**
* User navigates to the registration page. 
* User provides personal information such as name, email, and password.<br>

**System Interactions:**
* System validates the provided information. 
* If validation is successful, the system creates a new user account. 
* If validation fails or there are errors, the system displays appropriate error messages. <br>

**Expected Output:** Confirmation of successful registration or error messages for unsuccessful registration attempts.<br>

**User Registration with valid fields**<br>

![User Registration with valid fields](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-01.jpg)<br>

**After User Registration Saved Credentials**<br>

![After User Registration Saved Credentials](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/Ud-02.jpg)<br>

**Invalid Field Values**<br>

![Invalid Field Values](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-03.jpg)<br>

#### Use Case 2: User Authentication
**Goal:** As a registered user (Student or Instructor), I want to securely authenticate myself to access the platform.<br>
**Input:**
* User navigates to the login page. 
* User enters their username (email) and password.

**System Interactions:**
* System validates the credentials. 
* If credentials are valid, system grants access to the user's account.
* If credentials are invalid, system displays an error message. <br>

**Expected Output:** Successful login, granting access to user's profile  or error message for invalid credentials.<br>

**Login Page**<br>

![Login Page](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-04.jpg)<br>

**User with valid credentials**<br>

![User with valid credentials](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-05.jpg)<br>

**With Valid credentials granting access to user's profile Dashboard**<br>

![With Valid credentials granting access to user's profile Dashboard](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-06.jpg)<br>

**With Invalid credentials and error**<br>

![With Invalid credentials and error ](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-07.jpg)<br>


#### Use Case 3: Course Catalog
**Goal:** As a student, I want to browse available courses and view detailed information about courses.<br>
**Input:**
* Student navigates to the course catalog.
* Student utilizes search and filtering options to find courses matching their interests or requirements.
* Student clicks on a course to view detailed information.

**System Interactions:**
* System presents a list of available courses with relevant details such as title and description.
* Student can click on a course to view more detailed information.
* System provides options for sorting and filtering courses based on criteria like subject or discipline.<br>

**Expected Output:** Student interacts with the course catalog, viewing detailed information about available courses.<br>

**Without any Filters**<br>

![Without any Filters](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-08.jpg)<br>

**With search option**<br>

![With search option](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-09.jpg)<br>

**With Filters Applied**<br>

![With Filters Applied](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-10.jpg)<br>

![Course](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-11.jpg)<br>

#### Use Case 4: Browse and Enroll in Courses
**Goal:** As a student, I want to browse available courses and enroll in courses that I am interested in.<br>
**Input:**
* Student navigates to the course catalog.
* Student browses available courses or uses search and filtering options to find specific courses.
* Students go through course information across various subjects and disciplines.<br>

**System Interactions:** 
* If satisfied, Student enrolls in the course.
* Student receives confirmation of successful enrollment.<br>

**Expected Output:** Successful enrollment of courses.<br>

**Course Ready For Enrollment**<br>

![Course Ready For Enrollment](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-12.jpg)<br>

**When we click on Enroll Button**<br>

![When we click on Enroll Button](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-13.jpg)<br>

**Successfully enrollment of courses**<br>

![Successfully enrollment of courses](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-14.jpg)<br>


#### Use Case 5:Course Dashboard
**Goal:** As a student, I want to interact with a user-friendly course dashboard that logically organizes course content for easy navigation.<br>
**Input:**
* Student accesses the course dashboard for the enrolled course.<br>
* Student navigates through different sections of the dashboard.<br>

**System Interactions:** 
* System displays a organized course dashboard.<br>
* Student clicks on various sections to access course materials and track progress.<br>

**Expected Output:** Student interacts with a logically organized course dashboard, facilitating easy navigation and access to course content.<br>

**Course Dashboard **<br>

![Course Dashboard](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-15.jpg)<br>


#### Use Case 6: Access Course Content
**Goal:** As an enrolled student, I want to access course materials such as video lectures, reading materials, assignments, and quizzes.<br>
**Input:**
* Student selects the enrolled course they want to access.
* Student selects a specific item (video lecture, reading material, assignment, quiz) to view.<br>

**System Interactions:** 
* System presents the course dashboard with video lectures, reading materials, assignments, and quizzes.
* System retrieves and displays the selected content.
* Student interacts with the content as needed. <br>

**Expected Output:** Student will be able able to access all the course content.
#### Use Case 7: Complete quizzes and assignments.
**Goal:** As a student, I want to complete quizzes and assignments to assess my learning progress.<br>
**Input:**
* Student navigates to the course dashboard.
* Student selects the quiz or assignment they want to complete. <br>

**System Interactions:** 
* Student completes the quiz or assignment.
* System evaluates the user's responses and provides feedback.
* System updates user progress based on completed quizzes and assignments. <br>

**Expected Output:** Student will be able to complete Quizzes and Assignments.
#### Use Case 8: Progress Tracker
**Goal:** As a student, I want to track my overall learning progress, showing completed and pending tasks.<br>
**Input:**
* Student can click on a specific course to view detailed progress information.<br>

**System Interactions:** 
* System displays a summary of completed tasks and pending tasks for each enrolled course.
* System provides detailed progress information such as completed or pending lectures, assignments, and quizzes. <br>

**Expected Output:** Progress tracker showing completed and pending tasks.<br>

**Overall Course and Enrollment Tracking**<br>

![Overall Course and Enrollment Tracking](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/technical/userdoc-screenshots/ud-16.jpg)<br>

**User case Diagram**

![ER Diagram](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/final_submission/demo/images/updatedUsecaselayout.png)
