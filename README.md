# Task 3: Secure Database-Driven Student Management System

## 1. Project Overview
This application is a secure, database-driven Student Management System built using Python and Flask. It builds upon user authentication fundamentals by implementing full Create, Read, Update, and Delete (CRUD) operations. These routes are fully protected, meaning only successfully authenticated users can view, modify, or delete student records by Hardik Rathore.

## 2. Tech Stack & Environment
* **Backend Framework:** Python 3 + Flask
* **Database Engine:** SQLite (Embedded, serverless file-based system)
* **Security & Hashing:** Werkzeug Security (`generate_password_hash`, `check_password_hash`)
* **Session Management:** Flask built-in client-side signed cookie sessions
* **Frontend UI:** Semantically structured HTML5 and custom CSS3 stylesheets

## 3. Database Schema Design

### `users` Table (Authentication Layer)
Tracks registry footprints used to authenticate portal entry.
* `id` (INTEGER, PRIMARY KEY, AUTOINCREMENT): Unique sequence key tracker.
* `username` (TEXT, UNIQUE): Unique identifier for login checks.
* `password` (TEXT): Encrypted string representation of the password hash.

### `students` Table (CRUD Data Layer)
Stores system entity variables updated by logged-in users.
* `id` (INTEGER, PRIMARY KEY, AUTOINCREMENT): Unique primary identifier key.
* `name` (TEXT): Core string parameter storing the student's full name.
* `email` (TEXT): Communication contact string entry.
* `course` (TEXT): Assigned educational target track parameters.

## 4. Security & Authentication Flow Description

### Authentication Lifecycle:
1. **User Registration:** Plaintext passwords submitted through `/register` are intercepted immediately by `generate_password_hash()`. The system stores only this secure PBKDF2 cryptographic signature in the database, never plaintext passwords.
2. **User Login Authentication:** When a user logs in, `check_password_hash()` compares the submitted plaintext password with the hashed copy in the database.
3. **Session Interception Check:** If valid, the unique identity handle is committed to the client-side cryptographically signed tracking variable: `session['user'] = username`.
4. **Access Control Layer Protection:** Every operational route handles validation explicitly. If a request lacks a matching active `session['user']` footprint, it terminates with an automatic HTTP redirection command to `/login`.
5. **Secure Session Revocation:** Triggering `/logout` invokes `session.pop('user', None)`. This completely invalidates the cookie context, immediately blocking subsequent access to protected sub-pages.

## 5. CRUD Operations Data Flow Description

The application processes CRUD lifecycles through precise routing operations:

       [ Browser Form Client ]  <============== Jinja2 UI rendering =============+
                 │                                                               │
        HTTP POST Form Request                                           Data Rows Collection
                 │                                                               │
                 ▼                                                               │
     [ Route Endpoint Logic ] ─── SQL Commands Execution ───► [ database.db (SQLite) ]

### I. Create (`/add-student`)
* **Request Processing Loop:** Accepts HTTP `GET` to display the blank input fields inside `add_student.html`.
* **Execution Flow:** Submitting the form fires an HTTP `POST` containing string payloads (`name`, `email`, `course`).
* **Database Action:** Opens a connection string context, parses values, runs `INSERT INTO students (name, email, course) VALUES (?, ?, ?)`, runs a commit transaction block, and safely disconnects.
* **UX Redirection:** Routes user path back to `/students` display tables.

### II. Read (`/students`)
* **Request Processing Loop:** Intercepts incoming `GET` instructions aiming to access the students panel.
* **Execution Flow:** Connects to the database and runs `SELECT * FROM students`.
* **Database Action:** Resolves the internal engine data stream array rows structure utilizing `.fetchall()`.
* **UX Redirection:** Feeds data results cleanly into the Jinja2 context block variable engine loop inside `students.html` to generate a dynamic HTML data table UI layout structure.

### III. Update (`/edit/<int:id>`)
* **Request Processing Loop:** Accepts the target context identifier (`id`) dynamically passed via URLs.
* **Execution Flow:** The initial `GET` request runs `SELECT * FROM students WHERE id = ?` to load existing record data into the form inputs of `edit_student.html`.
* **Database Action:** Submitting changes executes an HTTP `POST` that fires an `UPDATE students SET name=?, email=?, course=? WHERE id=?` database query.
* **UX Redirection:** Commits updates permanently and returns the user to `/students`.

### IV. Delete (`/delete/<int:id>`)
* **Request Processing Loop:** Listens for incoming calls routed via action control links targeting specific primary key entries.
* **Execution Flow:** Bypasses visual form steps entirely and goes straight to the database logic tier.
* **Database Action:** Runs `DELETE FROM students WHERE id=?` using the URL parameter variable safely via query sanitation syntax.
* **UX Redirection:** Re-runs database query sync procedures and structural tables layout refreshes automatically by redirecting to `/students`.