# Phase 3: Backend & Database Mastery (Weeks 6-8)

The "Engine Room" of your applications. This is where data lives and logic is processed.

## 1. Node.js & Express.js
### Concepts to Learn
- **Node Core:** File System (fs), Path, Event Emitter.
- **Express Basics:** Routing, Request/Response objects.
- **Middleware:** Built-in, Custom, and Third-party (CORS, Morgan, Helmet).
- **MVC Pattern:** Model-View-Controller architecture.
- **Error Handling:** Centralized error handling in Express.

### Why it is important
Node allows JS to run on the server. Express simplifies the complex Node APIs into a clean, readable framework for building APIs.

### Practical Tasks
- **Mini-Project:** Create a simple CLI tool that organizes files in a folder.
- **Challenge:** Build a REST API for a "Book Store" with full CRUD (Create, Read, Update, Delete).

---

## 2. MongoDB & Mongoose
### Concepts to Learn
- **NoSQL Basics:** Collections vs Documents.
- **Mongoose Schema:** Validation, Virtuals, Middlewares (Hooks).
- **CRUD Operations:** Finding, Filtering, Sorting, Pagination.
- **Advanced Queries:** Population (Joins), Aggregation Pipelines.

### Why it is important
Databases are the heart of any app. Mongoose provides a structured way to interact with the flexible nature of MongoDB.

### Practical Tasks
- **Mini-Project:** Design a database schema for a "Task Management" app.
- **Challenge:** Build a search feature using MongoDB's `$regex` or Aggregation for "top-rated" items.

### Common Mistakes
- Storing everything in one massive document (avoiding "The Blob").
- Not handling database connection errors.

---

## 3. REST API Design
### Concepts to Learn
- **HTTP Methods:** GET, POST, PUT, DELETE, PATCH.
- **Status Codes:** 200, 201, 400, 401, 404, 500.
- **Environment Variables:** Using `.env` for secrets (API Keys, DB URIs).
- **Input Validation:** Using `Zod` or `Joi`.

### Why it is important
A well-designed API is easy to consume and secure. Using `.env` is mandatory for security.

### Practical Tasks
- **Mini-Project:** Secure your "Book Store" API by validating inputs with Zod.
- **Challenge:** Implement pagination (limit/offset) for your API responses.

### Tools to Learn
- **Postman/Insomnia:** For testing APIs.
- **MongoDB Atlas:** Cloud database hosting.
- **Nodemon:** For automatic server restarts.
