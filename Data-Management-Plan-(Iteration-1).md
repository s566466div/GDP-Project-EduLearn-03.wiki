# Data Management Plan (Iteration 1)

## Summary of Data to Store:

1. **User Data:**
   - User ID 
   - Name
   - Email
   - Password 
   - User type (student or instructor)
   

2. **Course Data:**
   - Course ID (auto-generated)
   - Course name
   - Course description
   - Instructor ID (foreign key referencing User ID)
   - Enrollment status

3. **Course Content:**
   - Content ID (auto-generated)
   - Course ID (foreign key referencing Course ID)
   - Content type (video lecture, reading material, assignment, quiz)
   - Content title
   - Content URL or file path

4. **User Progress:**
   - User ID (foreign key referencing User ID)
   - Course ID (foreign key referencing Course ID)
   - Completed tasks (lectures, assignments, quizzes)
   - Pending tasks
   - Progress percentage


![ER Diagram](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/images/erdmp.png)

### Initial Plans for Data Security:

1. **Access Restriction:**
   - Implement role-based access control to restrict access to sensitive data.
   - Users can only access their own data and course-related data they are enrolled in.
   - Instructors have additional access rights to manage course content and view student progress.

2. **Encryption:**
   - Encrypt sensitive user information such as passwords using strong encryption algorithms (e.g., bcrypt).
   - Use HTTPS protocol for secure data transmission between client and server.

## Mapping of Functional Requirements to Data Storage:

 1. **User Registration & Authentication:**
   - User data (User ID, password , User Type ,Name, Email) are stored in the database.
   - Authentication mechanism validates user credentials during login.
 
2. **Browse and Enroll in Courses:**
   - Course data stored in the database, including instructor ID and enrollment status.
   - User can browse available courses and enroll in them based on Course ID.
   - User can use the course description to know about the course.

3. **Access Course Content:**
   - Course content stored in the database with proper associations to courses (Content ID).
   - User can access course materials using the (Course ID) and the Type using Content Type.
   - User can view the content( Content Title) and access them(Content File Path).
 
4. **Quizzes:**
   - User can access the quiz (Quiz ID) of the specific course(Course ID).
   - User can attempt the quiz ( Quiz Title, Description, Due date, Maximum Score)

5. **Assignments:**
   - User can access the assignment (assignment ID) of the specific course(Course ID).
   - User can view other information related to the assignment( Assignment Title, Description, Due date, Maximum Score).

6. **Progress Tracker:**
   - User progress data stored and updated in the database.
   - User can access this using their User ID for a particular course (Course ID)
   - Users can track their overall learning progress(Progress Percentage), showing completed and pending tasks.



