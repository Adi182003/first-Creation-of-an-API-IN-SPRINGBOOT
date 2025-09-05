# Spring Boot Employee Management REST API

A simple RESTful API for managing a list of employees, built with Spring Boot. This project provides basic endpoints to retrieve and add employees using an in-memory data store.

***

## Features ✨

* **Get all employees**: Retrieve a complete list of all employees.
* **Add a new employee**: Add a new employee to the list.
* **In-Memory Storage**: Uses a simple Java `List` to store data, so no database is required.
* **Maven Build**: Easy to build and run using the Maven wrapper.

***

## Technologies Used 🛠️

* **Java 17**
* **Spring Boot 3.x**
* **Spring Web**
* **Maven**

***

## Prerequisites

Before you begin, ensure you have the following installed on your system:
* JDK (Java Development Kit) 17 or newer
* Apache Maven

***

## Getting Started

To get a local copy up and running, follow these simple steps.

### 1. Clone the repository

```bash
git clone <your-repository-url>

### 2. Navigate to the project directory
Bash

cd demo
3. Run the application
You can run the application using the Maven wrapper included in the project.

On macOS/Linux:

Bash

./mvnw spring-boot:run
On Windows:

Bash

mvnw.cmd spring-boot:run
The application will start on http://localhost:8080.

API Endpoints
Here are the available API endpoints and how to use them.

1. Get All Employees
Retrieves a JSON list of all employees.

Method: GET

URL: /employees/

Success Response:

Code: 200 OK

Content:

JSON

{
  "employeeList": [
    {
      "id": 1,
      "firstName": "Prem",
      "lastName": "Tiwari",
      "email": "prem@gmail.com"
    },
    {
      "id": 2,
      "firstName": "Vikash",
      "lastName": "Kumar",
      "email": "vikash@gmail.com"
    },
    {
      "id": 3,
      "firstName": "Ritesh",
      "lastName": "Ojha",
      "email": "ritesh@gmail.com"
    }
  ]
}
2. Add a New Employee
Creates a new employee and adds it to the list. The ID is generated automatically.

Method: POST

URL: /employees/

Request Body:

JSON

{
    "firstName": "Sonia",
    "lastName": "Sharma",
    "email": "sonia@example.com"
}
Success Response:

Code: 201 Created

Headers:

Location: http://localhost:8080/employees/4

Example curl command:

Bash

curl -X POST -H "Content-Type: application/json" -d '{"firstName": "Sonia", "lastName": "Sharma", "email": "sonia@example.com"}' http://localhost:8080/employees/
