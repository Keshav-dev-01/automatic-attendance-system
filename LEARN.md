# Learn the Automatic Attendance System

This guide teaches you how to understand the project step by step. It assumes you know basic Python and HTML, but not Flask or face recognition. Follow it in the stated order. Do not try to read every file at once.

## 1. What This Application Does

The system is a web application for managing attendance with three roles:

1. **Administrator** can manage users and view reports.
2. **Teacher** can register students and mark attendance.
3. **Student** can view attendance records and profile information.

A browser sends an HTTP request to a Flask route. The route checks login and role permissions, queries or updates the SQLite database, and renders an HTML template. Flask-SQLAlchemy provides database access, Flask-Login provides session authentication, and Jinja renders dynamic HTML.

The main request flow is:

```text
Browser
  -> Flask route in a *_portal/routes.py or authentication/routes.py file
  -> Database model in database/user.py
  -> Jinja template in templates/
  -> HTML response back to browser
```

For face-based attendance:

```text
Browser camera
  -> JavaScript captures an image
  -> POST request sends the image to a teacher route
  -> face_processing/photo.py validates or processes the image
  -> database/user.py stores the student or attendance result
  -> route renders feedback or an attendance page
```

## 2. Learn the Python and Web Basics First

Before reading the application, review these concepts:

- Python functions, classes, decorators, and imports
- Python dictionaries and lists
- HTML forms and HTTP methods `GET` and `POST`
- Flask routes and `render_template()`
- Flask blueprints
- Jinja variables such as `{{ value }}` and `{% if condition %}`
- SQLAlchemy models and database sessions
- Password hashing
- Flask sessions and login decorators
- The `__init__.py` package mechanism

Useful mental model:

- A **route** answers a URL.
- A **form** collects user input.
- A **model** represents a database table.
- A **template** decides what HTML appears in the browser.
- A **service or utility** performs a reusable operation.
- An **application factory** creates and configures the Flask app.

## 3. Start at the Application Entry Point

### Read this file first

**`attendance_app/app.py`**

This file contains `create_app()`.

Study the file in this order:

1. Find `create_app(config_name=None)`.
2. Understand why the app name and configuration are loaded.
3. Follow `db.init_app(app)` and `login_manager.init_app(app)`.
4. Locate the four blueprint imports.
5. Understand `app.register_blueprint(...)`.
6. Read the `/` home route.
7. Learn how `current_user.role` redirects administrators, teachers, and students.
8. Understand `db.create_all()` creating tables from imported models.
9. Read `if __name__ == '__main__'` and explain why the app starts through this block.

Questions to answer after reading:

- What is the purpose of an application factory?
- How does Flask decide which dashboard to open?
- What is a blueprint?
- Which blueprints are registered by the app?
- Why must database models be imported or otherwise registered before `db.create_all()`?

## 4. Learn the Configuration and Shared Extensions

### Read next

**`attendance_app/core/settings.py`**

Understand:

- `Config` contains shared settings.
- `SECRET_KEY` protects sessions and CSRF functionality.
- `SQLALCHEMY_DATABASE_URI` defines the database location.
- `SQLALCHEMY_TRACK_MODIFICATIONS` disables unnecessary change tracking.
- Session lifetime settings control login duration.
- Development, production, and testing classes inherit base settings.
- The `config` dictionary maps names to configuration classes.

**`attendance_app/core/extensions.py`**

Understand:

- `db = SQLAlchemy()` creates the shared database instance.
- `login_manager = LoginManager()` creates the login session manager.
- These objects are initialized later in `create_app()`.

Do not create a second database or login manager in each route. Reusing these shared instances keeps the app consistent.

## 5. Learn the Database Models

### Read this file carefully

**`attendance_app/database/user.py`**

Study it in this order:

1. Imports and the database instance
2. `UserRole` enum
3. `User` model
4. Password hash and password check methods
5. `Student` model
6. Student-photo relationship
7. `StudentPhoto` model
8. `Attendance` model
9. Relationships and foreign keys
10. `login_manager.user_loader`

### `UserRole`

The enum represents supported account types:

- `admin`
- `teacher`
- `student`

A database field stores the role value. Routes compare that value before permitting role-specific actions.

### `User`

The `User` model represents login accounts. Trace:

- Primary key
- Unique username and email fields
- Password hash
- Role
- Active status
- Relationship to a student profile

Never store or compare a raw password. The model uses Werkzeug password hashing.

### `Student`

The `Student` model represents an academic student profile. Trace:

- Link to `User`
- Unique student ID
- Main photo path
- Main face embedding
- Related photos and attendance records

### `StudentPhoto`

This model stores additional registered student photos and their individual embeddings. It allows the application to keep more than one image reference for recognition.

### `Attendance`

This model stores daily attendance decisions and includes:

- Which student attended
- Which teacher marked the record
- Attendance date and time
- Status
- Optional photo reference

The application creates separate records for present, absent, or other statuses according to route logic.

## 6. Learn Authentication and Authorization

### Read

**`attendance_app/authentication/forms.py`**

Follow:

1. `LoginForm`
2. Username field
3. Password field
4. Submit field
5. `RegisterForm`
6. Email, full name, password, confirmation, and role fields
7. Validators
8. Custom validation checks

Understand that Flask-WTF validates browser input before a route stores or processes it.

### Read

**`attendance_app/authentication/routes.py`**

Study `/auth/login`, `/auth/register`, and `/auth/logout`.

For login:

1. Redirect authenticated users to their role dashboard.
2. Instantiate `LoginForm`.
3. Validate submitted form data.
4. Query the `User` table by username.
5. Check the stored password hash.
6. Call `login_user()`.
7. Redirect to the requested page or role dashboard.

For registration:

1. Instantiate `RegisterForm`.
2. Validate input.
3. Create a `User` object.
4. Hash the password.
5. Add the object to the SQLAlchemy session.
6. Commit the transaction.
7. Redirect to login.

For logout:

1. Call `logout_user()`.
2. Add a flash message.
3. Redirect to login.

### Read

**`attendance_app/authentication/utils.py`**

Understand `login_required_with_role(role)`:

1. It wraps a route function.
2. It preserves route metadata.
3. It checks authentication.
4. It checks `current_user.role`.
5. It redirects or flashes a message when access is denied.

This decorator keeps role checks separate from route business logic.

## 7. Learn the Portal Structure

Flask blueprints divide the app by responsibility:

- `authentication/`
- `admin_portal/`
- `teacher_portal/`
- `student_portal/`

Each blueprint is usually created at the top of its `routes.py` file. Blueprint URLs are defined with route decorators.

### Read administrator routes

**`attendance_app/admin_portal/routes.py`**

Look for:

- Dashboard
- Manage users
- Add or update users
- Reports
- CSV export
- Statistics queries

For each route, trace:

1. URL and HTTP methods
2. Login and role decorators
3. Database query
4. Data sent to the template
5. HTML template rendered

### Read teacher routes

**`attendance_app/teacher_portal/routes.py`**

This is the largest route file. Read it function by function rather than line by line.

Learn these routes:

1. Dashboard statistics
2. Student list and filtering
3. Student profile
4. Student registration
5. Manual attendance
6. Camera attendance
7. Attendance records

For student registration, follow:

- Form or request values
- Student ID validation
- User creation
- Student profile creation
- Photo upload
- Embedding extraction
- Database commit

For attendance marking, follow:

- Student selection or camera image
- Photo validation
- Stored embedding retrieval
- Similarity or image comparison
- Present/absent record creation
- Duplicate attendance handling
- Flash or JSON response

### Read student routes

**`attendance_app/student_portal/routes.py`**

Follow:

1. Dashboard data
2. Attendance history query
3. Monthly statistics
4. Profile data
5. Role check

The routes should only expose the currently logged-in student's profile and records.

## 8. Learn Templates

Templates contain HTML and Jinja expressions. Start with shared layout first.

### Read

**`attendance_app/templates/base.html`**

Understand:

- Base navigation
- Logout link
- Flash-message rendering
- `{% block content %}`
- Template inheritance using `{% extends "base.html" %}`

### Read authentication templates

- `attendance_app/templates/authentication/login.html`
- `attendance_app/templates/authentication/register.html`

Trace every form field back to `LoginForm` or `RegisterForm` in `authentication/forms.py`.

### Read role templates

Admin:

- `attendance_app/templates/admin_portal/dashboard.html`
- `attendance_app/templates/admin_portal/users.html`
- `attendance_app/templates/admin_portal/add_user.html`
- `attendance_app/templates/admin_portal/reports.html`

Teacher:

- `attendance_app/templates/teacher_portal/dashboard.html`
- `attendance_app/templates/teacher_portal/student_list.html`
- `attendance_app/templates/teacher_portal/student_profile.html`
- `attendance_app/templates/teacher_portal/register_student.html`
- `attendance_app/templates/teacher_portal/mark_attendance.html`
- `attendance_app/templates/teacher_portal/mark_attendance_auto.html`
- `attendance_app/templates/teacher_portal/attendance_records.html`

Student:

- `attendance_app/templates/student_portal/dashboard.html`
- `attendance_app/templates/student_portal/profile.html`
- `attendance_app/templates/student_portal/attendance.html`

For every template, identify:

- Variables received from `render_template()`
- Links created with `url_for()`
- Forms and submitted field names
- If and for blocks
- Database values displayed
- Buttons that call routes

## 9. Learn Photo and Face Processing

### Read

**`attendance_app/face_processing/photo.py`**

Study:

- Allowed image extensions
- Static and upload folders
- Maximum file size
- Secure filename generation
- Timestamp and unique-name creation
- Pillow image loading
- ImageHash calculations
- Embedding extraction
- Face or image matching
- File cleanup behavior

Then compare it with usage in:

- `attendance_app/teacher_portal/routes.py`
- `attendance_app/database/user.py`

Trace a student photo from browser upload to database storage:

```text
Teacher page
  -> POST file
  -> save_upload_file()
  -> photo path returned
  -> extract_face_embedding()
  -> Student or StudentPhoto record
  -> db.session.commit()
```

For a camera frame, trace:

```text
Camera element
  -> canvas capture
  -> POST or AJAX request
  -> saved image
  -> face embedding comparison
  -> attendance record
```

## 10. Learn Static Files and Camera Browser Code

Read the browser JavaScript inside camera templates, especially:

- `attendance_app/templates/teacher_portal/mark_attendance.html`
- `attendance_app/templates/teacher_portal/mark_attendance_auto.html`
- `attendance_app/templates/teacher_portal/register_student.html`

Understand:

- `navigator.mediaDevices.getUserMedia()` requests camera access.
- `<video>` displays the live camera stream.
- `<canvas>` captures a frame.
- `canvas.toBlob()` creates image data.
- `fetch()` or a form submits image data.
- `FileReader` may convert local data.
- JavaScript error states handle blocked cameras or capture failures.

## 11. Learn Database Setup and Maintenance

### Read

**`tools/setup_db.py`**

Understand:

- `init_db()` creates tables.
- `reset_db()` asks for confirmation.
- `reset_db()` calls `db.drop_all()` and `db.create_all()`.
- `add_test_data()` adds sample records only when explicitly requested.
- Command-line arguments decide which operation runs.

### Read

**`tools/debug_students.py`**

This tool prints each student and available embedding information. Use it to verify database state without using a browser.

### Read

**`tools/test_embedding.py`**

This tool compares embedding values for a student. Use it as a focused debugging script for face-processing changes.

## 12. Learn the Database Reset Workflow

Database reset is a destructive operation. Follow this sequence:

1. Start the app or create an application context.
2. Call `db.drop_all()` to remove tables.
3. Call `db.create_all()` to recreate empty tables.
4. Clear uploaded photos when those files should also be removed.
5. Verify counts for users, students, photos, and attendance records.

Do not place a destructive reset call in normal startup code. It belongs only in a maintenance script or guarded command.

## 13. Learn Configuration Safely

Read `attendance_app/core/settings.py` and identify:

- Secret key
- SQLite database URL
- Session lifetime
- Debug mode
- Testing database

Do not put real passwords or API keys in source code or commit `.env` values. Use environment variables and keep `.env` out of version control.

## 14. Debug in the Correct Order

When a login problem occurs:

1. Read `authentication/routes.py`.
2. Read `authentication/forms.py`.
3. Verify `database/user.py` password methods.
4. Inspect the database with `tools/setup_db.py` or a database browser.
5. Check `app.py` login view configuration.

When an attendance problem occurs:

1. Read the specific route in `teacher_portal/routes.py`.
2. Read the matching HTML or camera template.
3. Read `face_processing/photo.py`.
4. Inspect `StudentPhoto` and `Attendance` models.
5. Verify whether a student or attendance record was committed.

When a 404 or template error occurs:

1. Check the blueprint name.
2. Check route decorators in `routes.py`.
3. Check `url_for()` names in templates.
4. Check the exact template path.
5. Confirm the template exists under `attendance_app/templates/`.

## 15. Recommended Learning Sessions

### Session 1: Application Startup

Read and explain:

- `attendance_app/app.py`
- `attendance_app/core/settings.py`
- `attendance_app/core/extensions.py`

After this session, create a diagram showing application factory to blueprint registration.

### Session 2: Authentication

Read and explain:

- `attendance_app/authentication/forms.py`
- `attendance_app/authentication/routes.py`
- `attendance_app/authentication/utils.py`
- `attendance_app/templates/authentication/login.html`
- `attendance_app/templates/authentication/register.html`

After this session, follow one login request from form submission to dashboard redirect.

### Session 3: Database

Read and explain:

- `attendance_app/database/user.py`
- `tools/setup_db.py`
- `tools/debug_students.py`

After this session, create a database relationship diagram.

### Session 4: Teacher Features

Read and explain:

- `attendance_app/teacher_portal/routes.py`
- `attendance_app/templates/teacher_portal/register_student.html`
- `attendance_app/templates/teacher_portal/student_list.html`
- `attendance_app/templates/teacher_portal/student_profile.html`
- `attendance_app/templates/teacher_portal/attendance_records.html`

After this session, follow the complete student-registration flow.

### Session 5: Attendance Capture

Read and explain:

- `attendance_app/templates/teacher_portal/mark_attendance.html`
- `attendance_app/templates/teacher_portal/mark_attendance_auto.html`
- `attendance_app/face_processing/photo.py`
- `Attendance` model in `attendance_app/database/user.py`

After this session, follow one captured photo through an attendance result.

### Session 6: Student and Admin Features

Read and explain:

- `attendance_app/student_portal/routes.py`
- `attendance_app/admin_portal/routes.py`
- Student templates
- Admin templates

After this session, compare route permission checks and data exposure for all roles.

## 16. Complete File-By-File Reading Order

Read these files in the following order.

### Level 1: Start Here

1. `README.md` — Project summary and commands
2. `PROJECT_STRUCTURE.md` — High-level package map
3. `attendance_app/app.py` — Application startup and blueprint registration
4. `attendance_app/core/settings.py` — Configuration values
5. `attendance_app/core/extensions.py` — Shared database and login objects

### Level 2: Database and Authentication

6. `attendance_app/database/user.py` — All core database models
7. `attendance_app/authentication/forms.py` — Login and registration form fields
8. `attendance_app/authentication/utils.py` — Role authorization decorator
9. `attendance_app/authentication/routes.py` — Login, registration, and logout
10. `attendance_app/templates/base.html` — Shared page layout
11. `attendance_app/templates/authentication/login.html` — Login form display
12. `attendance_app/templates/authentication/register.html` — Registration form display

### Level 3: Admin Features

13. `attendance_app/admin_portal/routes.py` — Admin route logic
14. `attendance_app/templates/admin_portal/dashboard.html`
15. `attendance_app/templates/admin_portal/users.html`
16. `attendance_app/templates/admin_portal/add_user.html`
17. `attendance_app/templates/admin_portal/reports.html`

### Level 4: Student Features

18. `attendance_app/student_portal/routes.py` — Student route logic
19. `attendance_app/templates/student_portal/dashboard.html`
20. `attendance_app/templates/student_portal/profile.html`
21. `attendance_app/templates/student_portal/attendance.html`

### Level 5: Teacher and Attendance Features

22. `attendance_app/teacher_portal/routes.py` — Main attendance workflow
23. `attendance_app/templates/teacher_portal/dashboard.html`
24. `attendance_app/templates/teacher_portal/student_list.html`
25. `attendance_app/templates/teacher_portal/student_profile.html`
26. `attendance_app/templates/teacher_portal/register_student.html`
27. `attendance_app/templates/teacher_portal/mark_attendance.html`
28. `attendance_app/templates/teacher_portal/mark_attendance_auto.html`
29. `attendance_app/templates/teacher_portal/attendance_records.html`

### Level 6: Image Processing

30. `attendance_app/face_processing/photo.py` — Upload, embedding, and matching utilities
31. `attendance_app/database/user.py` — Re-read photo and attendance relationships
32. The camera JavaScript inside the teacher registration and attendance templates

### Level 7: Maintenance and Debugging

33. `tools/setup_db.py` — Initialize, reset, or add test data
34. `tools/debug_students.py` — Inspect student and embedding records
35. `tools/test_embedding.py` — Test embedding comparison
36. `IMPLEMENTATION_GUIDE.md` — Implementation and production reference
37. `LEARN.md` — Review this guide as your project map

## 17. Exercises for Real Understanding

Complete these exercises without copying whole solutions:

1. Add a `print()` or debugger breakpoint to show the submitted username during login.
2. Draw the relationship between `User`, `Student`, `StudentPhoto`, and `Attendance`.
3. Find every place a student ID is created or queried.
4. Add a route that only an administrator can access.
5. Change a dashboard text label and trace which template controls it.
6. Inspect the SQLAlchemy object produced by `User.query.filter_by(...)`.
7. Trace one camera frame through the POST request and attendance database commit.
8. Reset the database and verify that every table is empty.
9. Explain the difference between authentication and authorization.
10. Explain why password hashes must not be stored as plain passwords.
11. Explain why role checks should occur in the backend, not only in HTML.
12. Find the route that creates an `Attendance` record and identify the fields it sets.
13. Identify one code path that can fail because of camera permissions.
14. Identify one code path that can fail because an uploaded photo is invalid.
15. Propose a safe production face-recognition replacement for the current matching code.

## 18. Final Knowledge Checklist

You are comfortable with the project when you can answer these questions:

- How does `python -m attendance_app.app` start the application?
- What does `create_app()` configure and register?
- How does Flask-Login know which user is logged in?
- How does the role decorator prevent unauthorized access?
- Which file contains the database relationships?
- What happens after a login form is submitted?
- How does a teacher register a student with a photo?
- How does a camera frame become an attendance result?
- Which file decides each dashboard page?
- How are Jinja templates connected to Python routes?
- How do database migrations or resets affect existing data?
- Which files should be changed for authentication, attendance, photos, or reports?

Once you can explain each request flow without looking at the code, you have moved beyond copying the project and toward understanding it.
