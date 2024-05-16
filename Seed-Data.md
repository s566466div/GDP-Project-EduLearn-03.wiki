# Seed Data
-- Users table seed data <br>
INSERT INTO users (user_id, email, password, user_type, name) VALUES<br>
('101', 'lakshmimanasag616@gmail.com', 'mansaManny@3_7_3', 'student', 'Lakshmi Manasa Gundala'),<br>
('202', 'srilatha789@gmail.com', 'sri@919563', 'student', 'SriLatha Yadala'),<br>
('303', 'parthasarathy123@gmail.com', 'sarathy89@92', 'student', 'Partha Sarathy Boda'),<br>
('404', 'divya@nwmissouri.edu', 'divyaNWM@5692', 'instructor', 'Divya Bathala'),<br>
('505', 'vani@nwmissouri.edu', 'VaniNWM@9_1_9', 'instructor', 'Vani Battu');<br>

-- Courses table seed data<br>
INSERT INTO courses (course_id, user_id, course_name, course_description, enrollment_status) VALUES<br>
('111', '101', 'Web Applications', 'Introduction to Web Applications', 'enrolled'),<br>
('222', '202', 'Java', 'Introduction to Java', 'enrolled'),<br>
('333', '101', 'Advanced Data Base', 'Introduction to Adavanced Data Base', 'enrolled'),<br>
('444', '303', 'Project Management', 'Introduction to Project Management', 'enrolled');<br>

-- Course content seed data<br>
INSERT INTO course_content (id, course_id, content_type, content_title, content_file_path) VALUES<br>
('11', '111', 'video lectures', 'Introduction to Web Applications', '/content/file/web_applications_lecture.mp4'),<br>
('22', '111', 'reading materials', 'Web Applications Basics', '/content/file/web_applications_basics.pdf'),<br>
('33', '222', 'video lectures', 'Introduction to Java', '/content/file/java_lecture.mp4'),<br>
('44', '222', 'reading materials', 'Java Fundamentals', '/content/file/java_fundamentals.pdf');<br>

-- Quizzes seed data<br>
INSERT INTO quizzes (id, course_id, quiz_title, description, due_date, maximum_score, grade) VALUES<br>
('1', '111', 'Web Applications Quiz 1', 'Test your knowledge on web applications', '2024-05-20', '100', 'A'),<br>
('2', '222', 'Java Quiz 1', 'Test your knowledge on Java programming', '2024-05-22', '100', 'A');<br>

-- Assignments seed data<br>
INSERT INTO assignments (id, course_id, assignment_title, description, due_date, maximum_score, grade) VALUES<br>
('1011', '111', 'Web Applications Assignment 1', 'Complete the web applications exercises', '2024-05-25', '100', 'A'),<br>
('1012', '222', 'Java Assignment 1', 'Complete the Java programming tasks', '2024-05-27', '100', 'A');<br>

-- User progress seed data<br>
INSERT INTO user_progress (user_id, course_id, completed_tasks, pending_tasks, progress_percentage) VALUES<br>
('101', '111', '2', '1', '66.67'),<br>
('202', '222', '1', '2', '33.33');<br>