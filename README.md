# database_programming_assignment_31679-2025

## 1. Business Problem
This project develops a Student Information System (SIS) designed to manage academic records. The primary business problem is tracking student enrollments and evaluating academic performance across different courses to identify high-achieving students and courses that may require curriculum adjustments.

## 2. Database Schema
The database consists of 4 relational tables:
* **Departments**: Stores academic department details (DepartmentID, Name).
* **Students**: Stores student demographics and links them to departments (StudentID, Name, DepartmentID).
* **Courses**: Stores course information and credits (CourseID, Name, Credits).
* **Enrollments**: A junction table recording student scores for specific courses (EnrollmentID, StudentID, CourseID, Score).

## 3. ER Diagram
Please refer to the ER_Diagram.png file uploaded in this repository.

## 4. CTE Implementations
* **Simple & Aggregate CTE:** Used `CoursePerformance` to calculate the average score and count of enrolled students per course.
* **Multiple CTEs:** Used `TopStudents` and `StudentDetails` sequentially to isolate students with scores >= 85 and join them with their respective department names in a clean, readable query.

## 5. Window Function Implementations
* **Ranking Functions:** Applied `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()` partitioned by `CourseID` to rank students based on their scores within each specific class.
* **Aggregate & Navigation Functions:** Utilized `AVG() OVER()` to show the course average next to individual student scores, and `LAG()` to determine the score difference between a student and the next highest-ranking peer.

## 6. Analysis and Findings
### Descriptive Analysis
We successfully ranked students within their courses and calculated the overall average performance for subjects like 'Database Programming' and 'Web Development'. 

### Diagnostic Analysis
By comparing individual scores to the CourseAverage using Window Functions, we identified that performance varies significantly depending on the department. The data suggests that certain technical courses have a wider gap between the highest and lowest scores.

### Prescriptive Analysis
The academic administration should implement targeted tutoring sessions for courses where the average score falls below 80%. Additionally, the top-ranked students identified via the multiple CTE query should be considered for academic scholarships or peer-tutoring roles.
