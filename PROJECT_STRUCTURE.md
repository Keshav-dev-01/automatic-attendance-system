# Project Structure

## Application Packages

- `attendance_app/app.py` — Flask application factory and home route.
- `attendance_app/core/settings.py` — Development, testing, and production configuration.
- `attendance_app/core/extensions.py` — Shared SQLAlchemy and Flask-Login instances.
- `attendance_app/authentication/` — Login, registration, logout, forms, and role authorization.
- `attendance_app/database/user.py` — User, student, photo, and attendance database models.
- `attendance_app/face_processing/photo.py` — Upload storage and face embedding/matching helpers.
- `attendance_app/admin_portal/routes.py` — Administrator dashboard, users, and reports.
- `attendance_app/teacher_portal/routes.py` — Student registration and attendance management.
- `attendance_app/student_portal/routes.py` — Student dashboard and attendance history.
- `attendance_app/templates/` — Shared and role-specific Jinja templates.
- `attendance_app/static/uploads/` — Uploaded and captured student photos.

## Repository Tools

- `tools/setup_db.py` — Initialize or reset the database.
- `tools/debug_students.py` — Inspect registered students and stored embeddings.
- `tools/test_embedding.py` — Check embedding comparison behavior.
- `scripts/start-app.txt` — Quick local start command and URL reference.

## Database Location

The default development database is SQLite and is managed by Flask-SQLAlchemy. It is created under the Flask instance configuration when the application initializes.

## Read Before Resetting

`tools/setup_db.py --reset` and direct `db.drop_all()` calls permanently remove users, students, photos, and attendance records. Back up the database and uploaded files before resetting data.
