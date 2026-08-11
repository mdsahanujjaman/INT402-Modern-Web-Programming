# INT402 — Modern Web Programming Tools and Techniques

> **Course Code:** INT402
> **Course:** Modern Web Programming Tools and Techniques
> **Credits:** 4
> **L-T-P:** 3-0-2
> **Academic Session:** 2026–27
> **Technology:** C# · .NET 10 · ASP.NET Core · MVC · Razor · Entity Framework Core · SQL Server · Web API · Postman

---

## 📌 About This Repository

This repository contains my complete **INT402 — Modern Web Programming Tools and Techniques** semester work.

It is designed as a single workspace for:

* C# programming
* Object-Oriented Programming
* .NET and .NET CLI
* ASP.NET Core MVC
* Razor Views
* Forms and Model Binding
* Validation
* Sessions and State Management
* Middleware
* Dependency Injection
* Authentication and Authorization
* Entity Framework Core
* SQL Server
* CRUD Operations
* RESTful Web APIs
* Postman API Testing
* Practical Programs
* Assignments
* Notes
* Viva Preparation
* Revision
* Final Integrated Project

---

# 🎯 Course Outcomes

| CO  | Course Outcome                                                                    | Status |
| --- | --------------------------------------------------------------------------------- | ------ |
| CO1 | Explain .NET Core architecture, C# fundamentals and development environment setup | ⬜      |
| CO2 | Apply C# programming constructs and OOP principles                                | ⬜      |
| CO3 | Develop ASP.NET Core MVC applications using Razor, model binding and validation   | ⬜      |
| CO4 | Apply middleware, dependency injection and authentication/authorization           | ⬜      |
| CO5 | Design SQL Server databases with tables, views and stored procedures              | ⬜      |
| CO6 | Develop RESTful Web APIs with CRUD operations and test using Postman              | ⬜      |

---

# 📚 Syllabus

## UNIT I — Introduction to .NET and C#

### Topics

* Introduction to ASP.NET Core
* Features of ASP.NET Core
* ASP.NET Core Version History
* .NET Framework vs .NET Core
* Development Environment
* VS Code
* Visual Studio
* .NET CLI
* .NET CLI Commands
* .NET Core Platform
* Introduction to C#
* History of C#
* C# Version History
* C# Code Execution
* Installing and Configuring C#

### Important CLI Commands

```bash
dotnet --info
dotnet --version
dotnet --list-sdks
dotnet --list-runtimes

dotnet new
dotnet new console
dotnet new mvc
dotnet new webapi

dotnet restore
dotnet build
dotnet run
dotnet clean

dotnet sln list
dotnet sln add

dotnet list package
dotnet add package
```

### Progress

* [ ] .NET Architecture
* [ ] ASP.NET Core Introduction
* [ ] .NET Framework vs .NET Core
* [ ] .NET CLI
* [ ] C# Introduction
* [ ] C# Execution
* [ ] Development Environment

---

# UNIT II — C# Programming Fundamentals

## Variables and Data Types

* Variables
* Constants
* Value Types
* Reference Types
* Type Conversion
* Type Casting

## Operators

* Arithmetic Operators
* Relational Operators
* Logical Operators
* Assignment Operators
* Unary Operators
* Conditional Operator
* Operator Precedence

## Conditional Statements

* `if`
* `if-else`
* `else-if`
* Nested `if`
* `switch`

## Loops

* `for`
* `while`
* `do-while`
* Nested Loops

## Jump Statements

* `break`
* `continue`
* `return`
* `goto`

## Arrays

* One-dimensional arrays
* Multidimensional arrays
* Jagged arrays
* Array manipulation
* Sorting
* Searching

## Strings

* String declaration
* Concatenation
* Interpolation
* String methods
* String manipulation

## Object-Oriented Programming

* Classes
* Objects
* Constructors
* Encapsulation
* Abstraction
* Inheritance
* Polymorphism
* Method Overloading
* Method Overriding
* Abstract Classes

## Exception Handling

* `try`
* `catch`
* `finally`
* `throw`
* Custom exceptions

### Progress

* [ ] Variables & Data Types
* [ ] Operators
* [ ] Conditional Statements
* [ ] Loops
* [ ] Jump Statements
* [ ] Arrays
* [ ] Strings
* [ ] Classes & Objects
* [ ] Constructors
* [ ] Encapsulation
* [ ] Abstraction
* [ ] Inheritance
* [ ] Polymorphism
* [ ] Abstract Classes
* [ ] Exception Handling
* [ ] File Handling

---

# UNIT III — Backend Development Using ASP.NET Core

## ASP.NET Core MVC

* ASP.NET Core Project Structure
* MVC Architecture
* Model
* View
* Controller
* Request Handling
* Routing
* Controller-View Communication

## Razor

* Razor View Engine
* Razor Syntax
* Code Blocks
* Expressions
* Layout
* Sections
* `_ViewStart`
* `_ViewImports`

## Data Passing

* ViewBag
* ViewData
* TempData

## State Management

* Sessions
* Cookies
* Query Strings
* State Management

## Forms

* ASP.NET Core Forms
* HTML Helpers
* Tag Helpers
* Model Binding
* Server-Side Validation
* Client-Side Validation
* Data Annotation Validation

### Progress

* [ ] MVC Architecture
* [ ] Project Structure
* [ ] Controllers
* [ ] Models
* [ ] Views
* [ ] Routing
* [ ] Razor Syntax
* [ ] Layout
* [ ] Sections
* [ ] ViewBag
* [ ] ViewData
* [ ] TempData
* [ ] Sessions
* [ ] QueryString
* [ ] Forms
* [ ] Model Binding
* [ ] Validation

---

# UNIT IV — ASP.NET MVC and Security

## Middleware

* Middleware Concept
* Request Pipeline
* Built-in Middleware
* Custom Middleware

## Dependency Injection

* Dependency Injection Concept
* Services
* Constructor Injection
* Transient
* Scoped
* Singleton

## Entity Framework Core

* Introduction to EF Core
* Code First
* Database First
* DbContext
* DbSet
* Models
* Migrations
* CRUD Operations

## Security

* Authentication
* Authorization
* Roles
* Identity
* Protected Resources

### Progress

* [ ] Middleware
* [ ] Request Pipeline
* [ ] Custom Middleware
* [ ] Dependency Injection
* [ ] Service Registration
* [ ] Service Lifetimes
* [ ] EF Core
* [ ] Code First
* [ ] Database First
* [ ] Migrations
* [ ] CRUD
* [ ] Authentication
* [ ] Authorization

---

# UNIT V — SQL Server

## Database Fundamentals

* Introduction to Databases
* Relational Databases
* SQL Server
* Database Objects

## SQL Commands

### DDL

```sql
CREATE
ALTER
DROP
TRUNCATE
```

### DML

```sql
INSERT
UPDATE
DELETE
```

### DQL

```sql
SELECT
```

## Tables

* Creating Tables
* Altering Tables
* Dropping Tables

## Constraints

* PRIMARY KEY
* FOREIGN KEY
* UNIQUE
* NOT NULL
* CHECK
* DEFAULT

## Clauses

* WHERE
* ORDER BY
* GROUP BY
* HAVING
* DISTINCT

## Operators

* Arithmetic
* Comparison
* Logical
* `LIKE`
* `IN`
* `BETWEEN`
* `IS NULL`

## Joins

* INNER JOIN
* LEFT JOIN
* RIGHT JOIN
* FULL JOIN
* CROSS JOIN

## Views

* Introduction to Views
* Creating Views
* User Defined Views

## Stored Procedures

* Introduction
* Creating Stored Procedures
* Parameters
* Executing Procedures
* User Defined Stored Procedures

### Progress

* [ ] Database Basics
* [ ] SQL Server
* [ ] DDL
* [ ] DML
* [ ] SELECT
* [ ] Tables
* [ ] Constraints
* [ ] Clauses
* [ ] Operators
* [ ] Joins
* [ ] Views
* [ ] Stored Procedures

---

# UNIT VI — ASP.NET Core Web API

## REST

* REST Architecture
* REST Principles
* HTTP Methods
* HTTP Status Codes
* JSON

## ASP.NET Core Web API

* Web API Project
* Controllers
* Routing
* Attribute Routing
* Convention-Based Routing
* Request/Response
* HTTP Methods

## CRUD

| Operation | HTTP Method |
| --------- | ----------- |
| Create    | POST        |
| Read      | GET         |
| Update    | PUT         |
| Delete    | DELETE      |

## API + Database

```text
Client
   ↓
HTTP Request
   ↓
ASP.NET Core Web API
   ↓
Controller
   ↓
Service
   ↓
Entity Framework Core
   ↓
SQL Server
   ↓
HTTP Response
```

## Testing

* Postman
* GET
* POST
* PUT
* DELETE
* Request Body
* Headers
* Status Codes
* JSON Response

### Progress

* [ ] REST
* [ ] HTTP
* [ ] Web API
* [ ] Controllers
* [ ] Routing
* [ ] Attribute Routing
* [ ] CRUD
* [ ] SQL Server Integration
* [ ] Postman
* [ ] API Testing

---

# 💻 Technology Stack

| Technology            | Purpose                      |
| --------------------- | ---------------------------- |
| C#                    | Programming Language         |
| .NET 10               | Development Platform         |
| ASP.NET Core          | Web Development              |
| MVC                   | Web Application Architecture |
| Razor                 | Server-Side UI               |
| Entity Framework Core | ORM / Database Access        |
| SQL Server            | Relational Database          |
| REST                  | API Architecture             |
| Web API               | Backend API                  |
| Postman               | API Testing                  |
| VS Code               | Development Environment      |
| Git                   | Version Control              |
| GitHub                | Repository Hosting           |

---

# 📂 Repository Structure

```text
INT402-Modern-Web-Programming/
│
├── INT402-Modern-Web-Programming.slnx
├── README.md
├── .gitignore
│
├── 00-Resources/
│   ├── Syllabus/
│   ├── Notes/
│   ├── PPT/
│   └── References/
│
├── 01-CSharp-Fundamentals/
│   └── CSharpPracticals/
│
├── 02-CSharp-OOP/
│   └── OOPPracticals/
│
├── 03-ASP.NET-MVC/
│   └── INT402MVC/
│
├── 04-Entity-Framework/
│   └── EmployeeManagement/
│
├── 05-Web-API/
│   └── INT402API/
│
├── 06-SQL-Server/
│   ├── 01-Basics.sql
│   ├── 02-Tables.sql
│   ├── 03-DML.sql
│   ├── 04-Constraints.sql
│   ├── 05-Clauses.sql
│   ├── 06-Joins.sql
│   ├── 07-Views.sql
│   ├── 08-Stored-Procedures.sql
│   └── Practice/
│
├── 07-Practical-Programs/
│
├── 08-Assignments/
│
├── 09-Postman/
│   ├── Collections/
│   └── Screenshots/
│
├── 10-Revision/
│   ├── Unit-I.md
│   ├── Unit-II.md
│   ├── Unit-III.md
│   ├── Unit-IV.md
│   ├── Unit-V.md
│   ├── Unit-VI.md
│   └── Viva/
│
└── 11-Final-Project/
    └── INT402-Final-Project/
```

---

# 🧪 Practical Experiments

## C# Console Programs

* [ ] Addition, subtraction, multiplication and division
* [ ] Swap two variables
* [ ] Check odd/even
* [ ] Find largest number using conditional operator
* [ ] Check leap year
* [ ] Calculate total marks, percentage and division
* [ ] Simple calculator
* [ ] Student marks for two students
* [ ] String concatenation
* [ ] Bubble Sort
* [ ] Personalized greeting
* [ ] File reading, manipulation and writing
* [ ] Exception handling

## ASP.NET Core / MVC

* [ ] Registration Form
* [ ] Session Management
* [ ] Basic Authentication
* [ ] MVC Controller and View
* [ ] Dependency Injection
* [ ] Entity Framework Employee CRUD

---

# 📋 Practical Tracker

| #  | Practical             | Status |
| -- | --------------------- | ------ |
| 01 | Calculator Operations | ⬜      |
| 02 | Swap Variables        | ⬜      |
| 03 | Odd / Even            | ⬜      |
| 04 | Largest Number        | ⬜      |
| 05 | Leap Year             | ⬜      |
| 06 | Student Marks         | ⬜      |
| 07 | Registration Form     | ⬜      |
| 08 | Exception Handling    | ⬜      |
| 09 | Session Management    | ⬜      |
| 10 | Simple Calculator     | ⬜      |
| 11 | Class and Object      | ⬜      |
| 12 | String Concatenation  | ⬜      |
| 13 | Dependency Injection  | ⬜      |
| 14 | EF Core Employee CRUD | ⬜      |
| 15 | MVC Controller + View | ⬜      |
| 16 | File Handling         | ⬜      |
| 17 | Bubble Sort           | ⬜      |
| 18 | Personalized Greeting | ⬜      |
| 19 | Basic Authentication  | ⬜      |

---

# 🛠️ Useful .NET CLI Commands

## Check Installation

```bash
dotnet --version
dotnet --info
dotnet --list-sdks
dotnet --list-runtimes
```

## Create Projects

```bash
dotnet new console
dotnet new mvc
dotnet new webapi
```

## Build and Run

```bash
dotnet restore
dotnet build
dotnet run
dotnet clean
```

## Solution Management

```bash
dotnet new sln
dotnet sln list
dotnet sln add
```

## Package Management

```bash
dotnet list package
dotnet list package --include-transitive
dotnet add package
```

---

# 🗄️ Entity Framework Core Workflow

```text
Create Model
     ↓
Create DbContext
     ↓
Configure SQL Server
     ↓
Create Migration
     ↓
Update Database
     ↓
Create CRUD
     ↓
Test
```

Typical commands:

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

---

# 🌐 Web API Workflow

```text
Create Web API
      ↓
Create Model
      ↓
Create DbContext
      ↓
Connect SQL Server
      ↓
Create Controller
      ↓
GET
POST
PUT
DELETE
      ↓
Test with Postman
```

---

# 🔐 Authentication Flow

```text
User
 ↓
Login
 ↓
Authentication
 ↓
Identity Verification
 ↓
Authorization
 ↓
Role / Permission Check
 ↓
Protected Resource
```

---

# 🧠 MVC Request Flow

```text
Browser
   ↓
HTTP Request
   ↓
Routing
   ↓
Controller
   ↓
Model / Service
   ↓
Database
   ↓
Controller
   ↓
Razor View
   ↓
HTML Response
   ↓
Browser
```

---

# 🔄 ASP.NET Core Middleware Pipeline

```text
HTTP Request
     ↓
Middleware 1
     ↓
Middleware 2
     ↓
Authentication
     ↓
Authorization
     ↓
Routing
     ↓
Controller
     ↓
Response
     ↑
Middleware
     ↑
Middleware
     ↑
HTTP Response
```

---

# 📝 Assignments

All course assignments will be stored here:

```text
08-Assignments/
```

Recommended structure:

```text
08-Assignments/
│
├── Assignment-01/
├── Assignment-02/
├── Assignment-03/
├── Assignment-04/
└── Assignment-05/
```

---

# 🧪 Postman

API collections and testing screenshots:

```text
09-Postman/
│
├── Collections/
└── Screenshots/
```

### API Testing Checklist

* [ ] GET
* [ ] GET by ID
* [ ] POST
* [ ] PUT
* [ ] DELETE
* [ ] Status Codes
* [ ] JSON Request
* [ ] JSON Response
* [ ] Error Handling
* [ ] Validation

---

# 🎓 Viva Preparation

Viva questions are maintained in:

```text
10-Revision/Viva/
```

Topics:

* [ ] C# Viva
* [ ] OOP Viva
* [ ] MVC Viva
* [ ] Razor Viva
* [ ] Dependency Injection Viva
* [ ] Entity Framework Viva
* [ ] SQL Server Viva
* [ ] Web API Viva
* [ ] Postman Viva

---

# 🔥 Important Interview / Viva Concepts

Before completing the course, I should be able to explain:

* What is .NET?
* What is ASP.NET Core?
* .NET Framework vs .NET Core
* What is CLR?
* What is C#?
* Value type vs reference type
* Class vs object
* Encapsulation
* Abstraction
* Inheritance
* Polymorphism
* Interface vs abstract class
* Exception handling
* MVC architecture
* Razor
* Model Binding
* ViewBag vs ViewData vs TempData
* Session
* Middleware
* Dependency Injection
* Scoped vs Singleton vs Transient
* Authentication vs Authorization
* Entity Framework Core
* Code First vs Database First
* Migration
* SQL joins
* Views
* Stored Procedures
* REST
* HTTP methods
* Web API
* Routing
* CRUD
* Postman

---

# 🚀 Final Integrated Project

The final project will combine the major concepts learned throughout INT402.

## Planned Stack

```text
Frontend
    ↓
Razor / ASP.NET Core MVC
    ↓
ASP.NET Core
    ↓
C#
    ↓
Dependency Injection
    ↓
Entity Framework Core
    ↓
SQL Server
```

Optional API layer:

```text
ASP.NET Core Web API
        ↓
      REST
        ↓
   Entity Framework
        ↓
     SQL Server
        ↓
     Postman
```

## Project Checklist

* [ ] Project Idea
* [ ] Requirements
* [ ] Database Design
* [ ] ER Diagram
* [ ] Models
* [ ] Controllers
* [ ] Views
* [ ] Razor
* [ ] Forms
* [ ] Validation
* [ ] Entity Framework Core
* [ ] CRUD
* [ ] Dependency Injection
* [ ] Middleware
* [ ] Authentication
* [ ] Authorization
* [ ] Web API
* [ ] Postman Testing
* [ ] Error Handling
* [ ] Documentation

---

# 📈 Semester Progress

## Unit Progress

```text
UNIT I      ⬜ 0%
UNIT II     ⬜ 0%
UNIT III    ⬜ 0%
UNIT IV     ⬜ 0%
UNIT V      ⬜ 0%
UNIT VI     ⬜ 0%
```

## Practical Progress

```text
Completed: 0 / 19

Progress: ⬜⬜⬜⬜⬜⬜⬜⬜⬜⬜
```

Update these values throughout the semester.

---

# 🧰 Development Environment

Current environment:

```text
Operating System : Windows
Architecture     : x64
IDE              : Visual Studio Code
SDK              : .NET 10
Language         : C#
Web Framework    : ASP.NET Core
Database         : SQL Server
ORM              : Entity Framework Core
API Testing      : Postman
Version Control  : Git
```

---

# 📌 Development Rules

1. Keep each practical simple and readable.
2. Follow meaningful naming conventions.
3. Comment code where concepts are being demonstrated.
4. Don't copy code without understanding it.
5. Test every application before marking it complete.
6. Keep database scripts organized.
7. Save important Postman requests.
8. Maintain revision notes while learning.
9. Commit major milestones to Git.
10. Keep this repository updated throughout the semester.

---

# 📚 Learning Order

Recommended order for INT402:

```text
C# Fundamentals
      ↓
C# OOP
      ↓
.NET CLI
      ↓
ASP.NET Core
      ↓
MVC
      ↓
Razor
      ↓
Forms + Model Binding
      ↓
Validation
      ↓
Sessions
      ↓
Middleware
      ↓
Dependency Injection
      ↓
SQL Server
      ↓
Entity Framework Core
      ↓
Authentication & Authorization
      ↓
Web API
      ↓
CRUD
      ↓
Postman
      ↓
Final Project
```

---

# 🎯 End Goal

By the end of INT402, I should be able to independently:

* Build C# console applications
* Apply OOP concepts
* Understand the .NET platform
* Create ASP.NET Core MVC applications
* Build Razor-based interfaces
* Handle forms and validation
* Manage sessions and state
* Create custom middleware
* Implement Dependency Injection
* Connect applications to SQL Server
* Use Entity Framework Core
* Implement CRUD operations
* Add authentication and authorization
* Build RESTful Web APIs
* Test APIs using Postman
* Build a complete database-backed ASP.NET Core application

---

## ⭐ INT402 Semester Mission

> **Learn → Code → Test → Document → Revise → Build**

This repository is my complete workspace for learning and practicing **Modern Web Programming with C#, .NET and ASP.NET Core** throughout the 2026–27 academic session.
