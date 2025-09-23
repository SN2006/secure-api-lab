# 📄 Document & Employee API

This project provides a simple REST API for managing documents and accessing the list of employees.  
The API supports authentication via HTTP headers and demonstrates basic authorization (user vs. admin), request logging, and CRUD operations for documents.

---

## 🚀 Installation & Run
   
1. Install dependencies:
   ```bash
   npm install
   ```
   
2. Start the server:
   ```bash
   npm start
   ```
   
4. Run the test client:
   ```bash
   npm test
   ```
   
---

## 🔑 Authentication

To access most endpoints you must provide the following headers:

- ```X-Login```: user login
- ```X-Password```: user password

## Endpoints

| Method & URL               | Description                         | Required Headers                              | Request Body (JSON)                          | Possible Responses                                                                                                           |
| -------------------------- | ----------------------------------- | --------------------------------------------- | -------------------------------------------- |------------------------------------------------------------------------------------------------------------------------------|
| **GET /documents**         | Retrieve all documents              | `X-Login`, `X-Password`                       | –                                            | `200 OK` – list of documents<br>`401 Unauthorized` – invalid credentials                                                     |
| **POST /documents**        | Create a new document               | `X-Login`, `X-Password`                       | `{ "title": "string", "content": "string" }` | `201 Created` – document created<br>`400 Bad Request` – missing fields<br>`401 Unauthorized` – invalid credentials           |
| **DELETE /documents/\:id** | Delete a document by ID             | `X-Login`, `X-Password`                       | –                                            | `204 No Content` – successfully deleted<br>`404 Not Found` – document not found<br>`401 Unauthorized` – invalid credentials  |
| **GET /employees**         | Retrieve all employees (admin only) | `X-Login`, `X-Password` (admin role required) | –                                            | `200 OK` – list of employees<br>`401 Unauthorized` – invalid credentials<br>`403 Forbidden` – access denied                  |

## 🔗 Repository

[Public Repository Link](https://github.com/SN2006/secure-api-lab)

## 📄 Work Report

The detailed report of this project is available in a separate document.  
You can find it here:

- [Project Report](REPORT.md)

> ℹ️ This report includes explanations, screenshots, and all relevant details about the implementation and testing of the project.
