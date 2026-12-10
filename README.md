# StudentMarkManagementSystem
https://studentmarkmanagementsystem-production.up.railway.app/



🎓 Student Mark Management System

A full-stack Student Mark Management System developed using Spring Boot, Spring Data JPA, MySQL, HTML, CSS, Bootstrap, and JavaScript.

This application helps manage student examination records efficiently. It supports adding, viewing, updating, and deleting student marks, along with threshold-based filtering, subject-wise reports, and top-N scorer rankings.

🚀 Technologies Used
Category	Technologies
Programming Language	Java
Backend Framework	Spring Boot
Persistence	Spring Data JPA
ORM Framework	Hibernate
Frontend	HTML5, CSS3, Bootstrap, JavaScript
Database	MySQL
API Architecture	RESTful Web Services
Build Tool	Maven
API Testing	Postman


🏛️ Application Architecture – 4 Layer Architecture
1. Presentation Layer – Controller
Handles HTTP requests and responses.
Exposes REST API endpoints.
Accepts request bodies, path variables, and query parameters.
Returns appropriate HTTP status codes.

Class: MarkController.java

2. Business Logic Layer – Service
Implements application business logic.
Validates marks between 0 and 100.
Ensures subject names are not blank.
Handles student mark processing.
Implements top-N scorer ranking using Pageable.

Classes: MarkService.java, MarkServiceImpl.java

3. Persistence Layer – Spring Data JPA
Handles database operations.
Uses JpaRepository for CRUD operations.
Implements custom derived query methods.
Supports filtering and sorting.

Class: MarkRepository.java

4. Database Layer – MySQL
Stores student examination records.
Uses the StudentMarks table.
Column	Data Type	Constraint
StudentID	INT	Primary Key, Auto Increment
StudentName	VARCHAR(100)	NOT NULL
Subject	VARCHAR(50)	NOT NULL
Marks	INT	NOT NULL
ExamDate	DATE	NOT NULL
🔗 REST API Endpoints

Base URL

http://localhost:8080/api/v1/marks

Student CRUD Operations
Operation	Method	Endpoint	Status
Add Student Marks	POST	/api/v1/marks	201
Display All Marks	GET	/api/v1/marks	200
Get Marks By ID	GET	/api/v1/marks/{studentId}	200
Update Student Marks	PUT	/api/v1/marks/{studentId}	200
Delete Student Marks	DELETE	/api/v1/marks/{studentId}	204
Reports & Filtering
Operation	Method	Endpoint	Status
Threshold Report	GET	/api/v1/marks/reports/threshold?minMarks=75	200
Subject-Wise Report	GET	/api/v1/marks/reports/subject?subject=Java	200
Top Scorers Report	GET	/api/v1/marks/reports/top?limit=5	200
⚙️ Custom Repository Methods
java
findByMarksGreaterThanEqual(Integer minMarks);

findBySubjectIgnoreCase(String subject);

findTopNByOrderByMarksDesc(Pageable pageable);


These methods support threshold filtering, case-insensitive subject searching, and top-N scorer retrieval.


🔗 Student Mark Management System – REST API Endpoints
Base URL:


text
http://localhost:8080/api/v1/marks
1. Student CRUD Operations
No.

Operation

HTTP Method

Endpoint

Status

1

Add Student Marks

POST

/api/v1/marks

201 CREATED

2

Display All Marks

GET

/api/v1/marks

200 OK

3

Get Marks By ID

GET

/api/v1/marks/{studentId}

200 OK

4

Update Student Marks

PUT

/api/v1/marks/{studentId}

200 OK

5

Delete Student Marks

DELETE

/api/v1/marks/{studentId}

204 NO CONTENT

2. Student Reports
No.

Operation

HTTP Method

Endpoint

Query Parameter

Status

6

Threshold Report

GET

/api/v1/marks/reports/threshold

minMarks

200 OK

7

Subject-Wise Report

GET

/api/v1/marks/reports/subject

subject

200 OK

8

Top Scorers Report

GET

/api/v1/marks/reports/top

limit

200 OK

3. Example API Requests
Add Student Marks


http
POST /api/v1/marks
Display All Student Marks


http
GET /api/v1/marks
Get Student By ID


http
GET /api/v1/marks/1
Update Student Marks


http
PUT /api/v1/marks/1
Delete Student Marks


http
DELETE /api/v1/marks/1
Threshold Report


http
GET /api/v1/marks/reports/threshold?minMarks=75
Subject-Wise Report


http
GET /api/v1/marks/reports/subject?subject=Java
Top 5 Scorers


http
GET /api/v1/marks/reports/top?limit=5

✨ Key Features
Complete CRUD operations for student marks.
Add and manage student examination records.
Search student records using Student ID.
Update and delete student marks.
Marks validation (0–100).
Subject name validation.
Threshold-based marks filtering.
Subject-wise report generation.
Case-insensitive subject searching.
Top-N scorer ranking using Pageable.
DTO-based request and response handling.
Responsive frontend using Bootstrap.
REST API integration with JavaScript.
MySQL database integration.
💡 Advantages
Easy Management: Simplifies student examination record management.
Data Validation: Prevents invalid marks and blank subject names.
Efficient Searching: Provides threshold-based and subject-wise filtering.
Quick Ranking: Retrieves top-performing students efficiently.
Maintainability: Four-layer architecture separates responsibilities.
Reusability: Service and repository components promote reusable code.
Scalability: Modular design supports future enhancements.
User-Friendly: Responsive frontend makes student record management easier.
🎯 Conclusion

The Student Mark Management System demonstrates the practical implementation of full-stack application development using Spring Boot, RESTful Web Services, Spring Data JPA, MySQL, HTML, CSS, Bootstrap, and JavaScript.

It provides an efficient solution for managing student examination records through CRUD operations, business validations, custom database queries, threshold reports, subject-wise filtering, and top-N scorer rankings.

This project demonstrates practical knowledge of Java backend development, REST API design, database integration, frontend development, and four-layer architecture.

👨‍💻 Author

Your Name

GitHub: Your GitHub Profile

⭐ If you find this project useful, don't forget to star the repository!

#IMAGES

!([DASHBOARD]([url](https://github.com/gowthamr9636-design/StudentMarkManagementSystem/blob/main/DASHBOARD.png)))
!([ADD DETAILS]([url](https://github.com/gowthamr9636-design/StudentMarkManagementSystem/blob/main/ADD%20DETAILS.png)))
!([EDIT DETAILS]([url](https://github.com/gowthamr9636-design/StudentMarkManagementSystem/blob/main/EDIT%20DETAILS.png)))
!([DELETE DETAILS]([url](https://github.com/gowthamr9636-design/StudentMarkManagementSystem/blob/main/DELETE%20DETAILS.png)))
