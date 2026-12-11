# Library-Management-System-REST-API
The Library Management REST API is a backend application that allows different applications to manage library information through HTTP requests. It provides endpoints to add books, retrieve book details, update book information and delete book records.
Library Management REST API
1. Project Title
Library Management System – REST API
2. Project Description
The Library Management REST API is a backend application that allows different applications to manage library information through HTTP requests.
It provides endpoints to add books, retrieve book details, update book information and delete book records.
3. Objectives
•	To understand REST API concepts.
•	To perform CRUD operations using HTTP methods.
•	To manage book information digitally.
•	To enable communication between client applications and the server.
4. Main Features
•	Add New Book
•	View All Books
•	Search Book by ID
•	Update Book Details
•	Delete Book Details
•	Manage Book Availability
5. Technologies Used
•	Backend: Node.js
•	Framework: Express.js
•	Database: MySQL
•	API Testing: Postman
•	Version Control: Git and GitHub
6. Team Members
Sr. No.	Name	Role
   Prachi 1	Team Leader
   Yogita 2	API Developer
   Payal 3	Database Developer
   Shravani 4	API Tester
   Rajeshwaree 5	Documentation
7. API Endpoints
HTTP Method	Endpoint	Description
GET	/api/books	Get all books
GET	/api/books/:id	Get book by ID
POST	/api/books	Add a new book
PUT	/api/books/:id	Update book details
DELETE	/api/books/:id	Delete a book
8. Project Structure
Library-Management-API/
│
├── server.js
├── routes/
│   └── bookRoutes.js
├── controllers/
│   └── bookController.js
├── config/
│   └── database.js
├── models/
│   └── bookModel.js
├── package.json
├── README.md
└── .gitignore
9. Agile Development Approach
The project will be developed using Agile sprints.
•	Sprint 1: API requirement analysis and database design.
•	Sprint 2: Create server and database connection.
•	Sprint 3: Implement GET and POST endpoints.
•	Sprint 4: Implement PUT and DELETE endpoints.
•	Sprint 5: Test APIs using Postman.
10. How to Run the Project
1.	Install Node.js.
2.	Clone the GitHub repository.
3.	Open the project folder in VS Code.
4.	Run npm install.
5.	Configure the MySQL database connection.
6.	Run node server.js.
7.	Open Postman.
8.	Test the API endpoints.
11. Future Enhancements
•	User Authentication
•	Book Issue and Return Management
•	Fine Calculation
•	Book Reservation System
12. Repository
This repository contains the source code and documentation of the Library Management REST API.
Project Type: REST API
Subject: Agile Process
