# StudentMarkManagementSystem
https://studentmarkmanagementsystem-production.up.railway.app/



🎓 Student Mark Management System
📌 Project Description

The Student Mark Management System is a full-stack web application developed using Spring Boot, Spring Data JPA, MySQL, HTML, CSS, Bootstrap, and JavaScript.

The application is designed to manage student examination marks efficiently. It allows users to add, view, update, and delete student mark records. It also provides report-generation features such as threshold-based filtering, subject-wise searching, and top-N student scorer rankings.

The project follows a 4-Layer Architecture to ensure proper separation of concerns, maintainability, scalability, and code reusability.

🚀 Technologies Used
Backend
Java
Spring Boot
Spring Data JPA
Hibernate ORM
RESTful Web Services
Maven
Frontend
HTML5
CSS3
Bootstrap
JavaScript
Database
MySQL
API Testing
Postman
🏗️ Project Structure
text
StudentMarkManagementSystem/
│
├── src/
│   ├── main/
│   │   ├── java/com/example/markmanagement/
│   │   │
│   │   ├── controller/
│   │   │   └── MarkController.java
│   │   │
│   │   ├── service/
│   │   │   ├── MarkService.java
│   │   │   └── MarkServiceImpl.java
│   │   │
│   │   ├── repository/
│   │   │   └── MarkRepository.java
│   │   │
│   │   ├── entity/
│   │   │   └── StudentMark.java
│   │   │
│   │   ├── dto/
│   │   │   └── StudentMarkDTO.java
│   │   │
│   │   └── MarkManagementApplication.java
│   │
│   └── resources/
│       └── application.properties
│
├── frontend/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
│
├── pom.xml
└── README.md

🏛️ Application Architecture – 4 Layers
Layer 1: Presentation Layer (REST Controller)

Class: MarkController.java

Handles incoming HTTP requests and responses.
Exposes REST API endpoints.
Accepts request bodies, path variables, and query parameters.
Returns appropriate HTTP status codes and response data.
Provides CRUD and reporting endpoints.
Layer 2: Business Logic Layer (Service)

Classes: MarkService.java, MarkServiceImpl.java

Implements application business logic.
Validates marks within the range of 0–100.
Ensures subject names are not blank.
Processes student mark records.
Implements threshold and subject-wise filtering.
Retrieves top-N scorers using Pageable.
Layer 3: Persistence Layer (Spring Data JPA)

Class: MarkRepository.java

Extends JpaRepository<StudentMark, Integer>.
Performs database operations.
Implements custom derived query methods.
Supports filtering and sorting of student records.

Custom Repository Methods:

java
findByMarksGreaterThanEqual(Integer minMarks);

findBySubjectIgnoreCase(String subject);

findTopNByOrderByMarksDesc(Pageable pageable);

Layer 4: Database Layer (MySQL)

Table Name: StudentMarks

Column	Data Type	Constraint
StudentID	INT	Primary Key, Auto Increment
StudentName	VARCHAR(100)	NOT NULL
Subject	VARCHAR(50)	NOT NULL
Marks	INT	NOT NULL
ExamDate	DATE	NOT NULL
🔗 REST API Endpoints

Base URL:

text
http://localhost:8080/api/v1/marks

CRUD Operations
No.	Operation	HTTP Method	Endpoint	Status
1	Add Student Marks	POST	/api/v1/marks	201 CREATED
2	Display All Marks	GET	/api/v1/marks	200 OK
3	Get Marks By ID	GET	/api/v1/marks/{studentId}	200 OK
4	Update Student Marks	PUT	/api/v1/marks/{studentId}	200 OK
5	Delete Student Marks	DELETE	/api/v1/marks/{studentId}	204 NO CONTENT
Reports & Filtering Operations
No.	Operation	HTTP Method	Endpoint	Status
6	Threshold Report	GET	/api/v1/marks/reports/threshold?minMarks=75	200 OK
7	Subject-Wise Report	GET	/api/v1/marks/reports/subject?subject=Java	200 OK
8	Top Scorers Report	GET	/api/v1/marks/reports/top?limit=5	200 OK
API Request Examples

1. Add Student Marks – POST

json
{
  "studentName": "Rahul",
  "subject": "Java",
  "marks": 95,
  "examDate": "2026-12-10"
}


2. Get Student By ID – GET

text
/api/v1/marks/1


3. Update Student Marks – PUT

json
{
  "studentName": "Rahul Kumar",
  "subject": "Spring Boot",
  "marks": 98,
  "examDate": "2026-12-10"
}


4. Delete Student Marks – DELETE

text
/api/v1/marks/1


5. Threshold Report – GET

text
/api/v1/marks/reports/threshold?minMarks=75


6. Subject-Wise Report – GET

text
/api/v1/marks/reports/subject?subject=Java


7. Top Scorers Report – GET

text
/api/v1/marks/reports/top?limit=5

✨ Frontend Features
Responsive user interface using HTML and Bootstrap.
Student marks entry form.
Input fields for student name, subject, marks, and exam date.
Date selection using HTML date input.
Display all student records in a table.
Edit and Delete actions for student records.
Minimum marks threshold filter.
Subject-wise report generation.
Top-N scorer selection.
Visual highlighting of pass and distinction categories (if implemented).
JavaScript integration with Spring Boot REST APIs.
⚙️ Backend Features
RESTful API development using Spring Boot.
Complete CRUD operations.
Four-layer architecture.
DTO-based request and response handling.
Spring Data JPA repository integration.
MySQL database connectivity.
Business logic implementation using Service architecture.
Marks validation between 0 and 100.
Subject non-blank validation.
Custom derived query methods.
Threshold-based marks filtering.
Case-insensitive subject searching.
Top-N scorer ranking using Pageable.
Appropriate HTTP response status codes.
💡 Advantages
Easy Management: Simplifies student marks management through a centralized application.
Time Saving: Reduces manual work involved in managing student examination records.
Data Accuracy: Validations help prevent invalid marks and blank subject names.
Efficient Searching: Allows filtering based on marks and subjects.
Quick Ranking: Retrieves top-performing students using pagination.
Maintainability: Four-layer architecture makes the application easier to modify and maintain.
Reusability: Service and repository components promote reusable code.
Scalability: Modular architecture supports future enhancements.
User-Friendly Interface: Bootstrap provides a responsive and accessible frontend.
🎯 Conclusion

The Student Mark Management System demonstrates the practical implementation of full-stack application development using Spring Boot, RESTful Web Services, Spring Data JPA, MySQL, HTML, Bootstrap, and JavaScript.

The application provides an efficient way to manage student examination records through CRUD operations, validation, threshold-based reports, subject-wise filtering, and top-N scorer rankings.

This project demonstrates practical knowledge of Java backend development, REST API design, database integration, frontend development, and layered software architecture.

It also provides a foundation for developing scalable, maintainable, and real-world student management applications.

👨‍💻 Author

Your Name

GitHub: https://github.com/your-username

⭐ If you find this project useful, don't forget to star the repository!

#IMAGES

!([DASHBOARD]([url](https://github.com/gowthamr9636-design/StudentMarkManagementSystem/blob/main/DASHBOARD.png)))
!([ADD DETAILS]([url](https://github.com/gowthamr9636-design/StudentMarkManagementSystem/blob/main/ADD%20DETAILS.png)))
!([EDIT DETAILS]([url](https://github.com/gowthamr9636-design/StudentMarkManagementSystem/blob/main/EDIT%20DETAILS.png)))
!([DELETE DETAILS]([url](https://github.com/gowthamr9636-design/StudentMarkManagementSystem/blob/main/DELETE%20DETAILS.png)))
