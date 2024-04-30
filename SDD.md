# Table of Contents
- [Introduction](#1-introduction)
- [system architecture](#2-system-architecture)
- [design patterns and principles](#3-design-patterns-and-principles)
- [data design](#4-data-design)
- [user interface](#5-user-interface)
- [dependency](#6-dependency)

# 1. Introduction

## 1.1 purpose
The purpose of the software design is to provide an overview of the development of online bookselling and to be a guide for software developers and architects who develop and examine the platform.

## 1.2 Scope
The project includes designing and implementing a book selling platform. This platform makes the customer see, search and buy the books he wants
Enabling the customer to manage his account, obtain the book catalog and shopping cart, order books, and view available books

# 2. System architecture

## 2.1 Overview 

The online book selling system works, where the consumer interacts with the application or browser for selling books online.
The system uses the web application workflow to communicate with the consumer's request and return the request to him
A database such as using SQL to manage book information and orders

## 2.2 Components

### Elements:
* **User Interface**: The user interface component includes the front end of browsers and applications, and the consumer can see books, search for books, and manage personal accounts. The interface is designed using html, css and a front-end framework

* **Database**: The database component stores all information and data for the library, including book details, consumer information, and order history. It is designed using a database schema, with tables for books, users and orders.
## 2.3 Interaction
The user interacts with the application, for example searching for a book, adding a book to the shopping cart, and the user interface sends requests to the application.
This request is then processed by a server-side application, which queries the database to obtain book information.
The server then sends the response to the application, thus updating the user interface or application to display the results of the consumer's additions.

# 3. Design Patterns and Principles
* **Observer Pattern**:The Observer pattern establishes a one-to-many dependency between objects, allowing multiple observers to be notified of changes in a subject . This is useful for real-time updates and notifications to customers.

* **Singleton Pattern**:The Singleton pattern ensures that a class has only one instance and provides a global point of access to that instance. This can be useful for managing resources such as database connections or user sessions in a fitness tracker website.

# 4. Data Design

<img src ="https://github.com/mahmoud-khudair/online-bookstore/blob/main/erd_online%20bookstore.png?raw=true">

# 5. user interface
<img src =https://github.com/mahmoud-khudair/online-bookstore/blob/main/UI.PNG>

<img src =https://github.com/mahmoud-khudair/online-bookstore/blob/main/seqdia.png>
# 6. dependency

* **External Libraries:** 


* **Services**
1. Shipping company 
2. online payment API
3. Cloud Serves
