# Automatic Attendance System

A Flask attendance application with role-based access for administrators, teachers, and students. It supports student registration, photo uploads, face-embedding comparison, attendance marking, and attendance reports.

## Features

- Secure login, logout, and registration
- Admin, teacher, and student dashboards
- Teacher-managed student registration
- Photo and face-embedding storage
- Manual and camera-based attendance marking
- Daily and monthly attendance records
- CSV report export
- SQLite development database

## Requirements

- Python 3.10 or newer
- Packages listed in `requirements.txt`
- Camera access on a supported browser for live attendance capture

## Install

On Windows, install dependencies for the selected Python interpreter:

```powershell
python -m pip install -r requirements.txt
```

Do not use a virtual environment unless it is intentionally selected in VS Code. The project currently runs with the system Python configured in Pylance.

## Run

From the project root:

```powershell
python -m attendance_app.app
```

Open:

```text
http://127.0.0.1:5000/auth/login
```

## Database

The development database is configured in `attendance_app/core/settings.py` and uses SQLite.

Create or update tables:

```powershell
python -c "from attendance_app.app import create_app; app=create_app('development'); app.app_context().push(); from attendance_app.core.extensions import db; db.create_all(); print('Database ready')"
```

Reset all users, students, photos, and attendance records:

```powershell
python -c "from attendance_app.app import create_app; app=create_app('development'); app.app_context().push(); from attendance_app.core.extensions import db; db.drop_all(); db.create_all(); print('Database reset')"
```

The reset operation deletes all application data. Uploaded files in `attendance_app/static/uploads/` should also be cleared separately if they are no longer needed.

## Project Structure

```text
attendance_app/
├── app.py                  # Flask application factory
├── core/                   # Settings and shared Flask extensions
├── authentication/         # Login, registration, forms, role guards
├── database/               # SQLAlchemy models
├── face_processing/        # Photo upload and face matching helpers
├── admin_portal/           # Admin routes
├── teacher_portal/         # Teacher routes
├── student_portal/         # Student routes
├── templates/              # Jinja HTML templates
└── static/uploads/         # Captured and registered photos

tools/                      # Database setup and debugging utilities
scripts/                    # Local run instructions
```

## Main Routes

- `/auth/login` — login
- `/auth/register` — account registration
- `/auth/logout` — logout
- `/admin/dashboard` — admin dashboard
- `/teacher/dashboard` — teacher dashboard
- `/teacher/register-student` — register a student
- `/teacher/mark-attendance` — mark attendance
- `/teacher/attendance-records` — attendance records
- `/student/dashboard` — student dashboard
- `/student/attendance` — student attendance history

## Maintenance Tools

Run database setup:

```powershell
python tools/setup_db.py
```

Reset the database:

```powershell
python tools/setup_db.py --reset
```

Debug stored student embeddings:

```powershell
python tools/debug_students.py
```

Test face embedding behavior:

```powershell
python tools/test_embedding.py
```

## Configuration

Configuration classes are in `attendance_app/core/settings.py`:

- `development` — local SQLite database and debug mode
- `production` — production settings
- `testing` — in-memory SQLite database

Use environment variables such as `SECRET_KEY` and `DATABASE_URL` when needed.
