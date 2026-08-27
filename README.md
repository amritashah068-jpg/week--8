# Full-Stack Task Management System: Frontend Integration with JWT Authentication and REST API Backend

**Author:** Amrita Shah  
**Student ID:** 114477  
**Department:** Computer Science and Information Technology, International American University  
**Course:** Web Development  
**Assignment:** Week 8 – Full-Stack Frontend Integration Project  
**Date:** August 27, 2026  
**GitHub Repository:** https://github.com/amritashah068-jpg/week--8  

---

## **Table of Contents**
- [Introduction](#introduction)
- [Implementation](#implementation)
  - [Backend Setup and Database Connection](#backend-setup-and-database-connection)
  - [Authentication Layer (JWT)](#authentication-layer-jwt)
  - [Frontend Task Management Logic](#frontend-task-management-logic)
  - [User Interface and Route Protection](#user-interface-and-route-protection)
  - [REST API Verification](#rest-api-verification)
- [Tech Stack](#tech-stack)
- [Installation & Setup](#installation--setup)
- [Environment Variables](#environment-variables)
- [API Endpoints](#api-endpoints)
- [Fixed Code Implementations](#fixed-code-implementations)
- [Results & Conclusion](#results--conclusion)
- [References](#references)

---

## **Introduction**

This project describes the design and implementation of a full-stack task management application built to connect a React-based client interface with an existing Node.js and Express REST API. The main goal of the project was to add a complete authentication layer using JSON Web Tokens (JWT) and to make sure that every task a user creates, edits, completes, or deletes is properly saved and updated in the MongoDB database through the backend routes.

The project brings together full-stack concepts: building REST endpoints, connecting a database, and linking that backend to a real, usable frontend interface. Instead of testing the API only through Postman, the interface lets a real user register, log in, and manage their own list of tasks, while the token generated at login controls what that user is allowed to see and change.

Token-based authentication keeps an application stateless while protecting private routes. As Jones et al. (2015) explain, a JSON Web Token carries signed claims that a server can verify without needing to store session data, which makes it well suited for a full-stack application.

---

## **Implementation**

### **Backend Setup and Database Connection**
The backend was built with Express and connected to a local MongoDB instance using Mongoose. The server was started from the command line, confirming that the database connection was successful and that the server was listening on port 5000 before any frontend requests were made[cite: 1]. Checking this connection first made it easier to catch configuration problems early[cite: 1].

### **Authentication Layer (JWT)**
The register and login logic lives inside `authController.js`[cite: 1]. When a new user registers, their password is hashed with bcrypt before it is stored[cite: 1]. When a user logs in, the controller checks the submitted password against the stored hash, and if it matches, it signs a new JWT containing the user's `id`[cite: 1]. This token is sent back to the frontend and attached to future requests to prove authentication[cite: 1].

On the client side, the login form sends credentials to the backend, and once a token is received, it is stored and attached as a Bearer token to every protected request[cite: 1]. This follows the stateless request-and-response cycle described by Fielding (2000)[cite: 1].

### **Frontend Task Management Logic**
The `Dashboard` component handles fetching, adding, updating, and deleting tasks[cite: 1]. Two main functions manage user actions: `toggleComplete`, which flips a task between complete and pending by sending a `PUT` request, and `deleteTask`, which removes a task after the `DELETE` request succeeds[cite: 1]. Both functions use `try-catch` blocks to provide error feedback if a request fails[cite: 1].

### **User Interface and Route Protection**
The registration page allows new users to create an account with an email and password[cite: 1]. Upon creation, the app redirects to the login screen, after which the dashboard route becomes accessible[cite: 1]. Unauthenticated users are automatically redirected to the login page[cite: 1].

Once logged in, the dashboard renders each task card with a title, description, due date, and action controls[cite: 1]. Completed tasks display a strikethrough styling[cite: 1].

### **REST API Verification**
Endpoints were verified in Postman prior to frontend integration[cite: 1]. Sending a login request with valid credentials returned a `200 OK` status and a signed JWT[cite: 1].

---

## **Tech Stack**

* **Frontend:** React, Axios, CSS / UI Styling[cite: 1]
* **Backend:** Node.js, Express.js[cite: 1]
* **Database:** MongoDB, Mongoose[cite: 1]
* **Authentication:** JSON Web Tokens (JWT), Bcrypt.js[cite: 1]

---

## **Installation & Setup**

### **1. Prerequisites**
* Node.js (v16+ installed)
* MongoDB instance running locally on port `27017` or via MongoDB Atlas[cite: 1]

### **2. Backend Setup**
```bash
cd backend
npm install
npm run dev
