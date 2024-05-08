# Data Management Plan (Iteration 1)

### 1. **User Registration & Authentication:**
   - User data (User ID, password , User Type ,Name, Email) are stored in the database.
   - Authentication mechanism validates user credentials during login.
 
### 2. **Browse and Enroll in Courses:**
   - Course data stored in the database, including instructor ID and enrollment status.
   - User can browse available courses and enroll in them based on Course ID.
   - User can use the course description to know about the course.

 
### 3. **Access Course Content:**
   - Course content stored in the database with proper associations to courses (Content ID).
   - User can access course materials using the (Course ID) and the Type using Content Type.
   - User can view the content( Content Title) and access them(Content File Path).
 
### 4. **Quizzes:**
   - User can access the quiz (Quiz ID) of the specific course(Course ID).
   - User can attempt the quiz ( Quiz Title, Description, Due date, Maximum Score)

### 5. **Assignments:**
   - User can access the assignment (assignment ID) of the specific course(Course ID).
   - User can view other information related to the assignment( Assignment Title, Description, Due date, Maximum Score).

###  6. **Progress Tracker:**
   - User progress data stored and updated in the database.
   - User can access this using their User ID for a particular course (Course ID)
   - Users can track their overall learning progress(Progress Percentage), showing completed and pending tasks.


![ER Diagram](https://github.com/s566466div/GDP-Project-EduLearn-03/blob/main/images/erdmp.png)
