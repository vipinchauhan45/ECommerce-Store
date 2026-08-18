# E-Commerce Website

## Project Objective

The objective of this project is to develop a basic e-commerce web application that demonstrates the integration of a frontend interface with a Django-based backend. The application provides user authentication, product browsing, shopping cart functionality, and backend APIs for managing e-commerce operations.

## Technologies Used

### Frontend

* HTML
* CSS
* JavaScript
* Bootstrap

### Backend

* Django (Python Web Framework)
* Django REST Framework
* JWT (JSON Web Token) Authentication

### Database

* SQLite

### Development Tools

* Visual Studio Code
* Postman
* Git

## Project Description

### 1. Frontend

The application begins with a **user registration and login system**. Users must authenticate before accessing the main application.

After successful login, users are redirected to the **Home Page**, where they can:

* Browse available products
* View product information
* Add products to the shopping cart
* Manage items in the cart
* Proceed with the purchasing process

The frontend is developed using HTML, CSS, JavaScript, and Bootstrap to provide a responsive and user-friendly interface.

### 2. Backend

The backend is developed using **Django** and **Django REST Framework**.

The application implements user authentication using Django's built-in authentication system. Registered users are stored in the database, and JWT-based authentication is used to generate secure access tokens during login.

The backend provides REST APIs for performing common operations such as:

* `GET` – Retrieve data
* `POST` – Create data
* `PUT` – Update data
* `PATCH` – Partially update data
* `DELETE` – Delete data

Django serializers are used to convert database objects into JSON format for communication between the frontend and backend.

The project also implements URL routing, authentication decorators, request handling, CSRF protection, and function-based views as part of the backend architecture.

## Key Features

* User registration
* User login and authentication
* JWT-based authorization
* Product listing
* Product details
* Shopping cart
* RESTful APIs
* CRUD operations
* Database integration
* JSON-based API communication
* Responsive frontend using Bootstrap

## Project Learning Outcomes

This project provides practical experience in developing a full-stack web application and demonstrates how frontend and backend components work together.

Through this project, the following concepts are explored:

* Frontend web development
* Backend development with Django
* REST API development
* User authentication and authorization
* Database management
* CRUD operations
* API testing with Postman
* Git and version control
* Integration of frontend and backend components

## Conclusion

The project demonstrates the development of a basic e-commerce platform using modern web development technologies. It provides a foundation for understanding how authentication, product management, shopping cart functionality, APIs, and databases can be integrated into a single web application.

The application can be further enhanced by adding features such as order management, payment integration, product search and filtering, order history, and an administrative dashboard.
