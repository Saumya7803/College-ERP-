# College ERP System

A web-based College ERP platform built with Django for managing students, staff, courses, attendance, results, notifications, and leave workflows.

## Developer Profile

- Name: Saumya Chaurasia
- GitHub: https://github.com/Saumya7803
- LinkedIn: https://www.linkedin.com/in/saumya-chaurasia-829a76273/

## Project Open List

1. Clone the repository
2. Create and activate a virtual environment
3. Install dependencies from `requirements.txt`
4. Run database migrations
5. Start the Django development server
6. Open the project in browser at `http://127.0.0.1:8000/`

## Technology Stack

| Category | Technology |
|---|---|
| Backend | Python, Django |
| Frontend | HTML, CSS, JavaScript, Bootstrap, AdminLTE |
| Database | SQLite (default), MySQL connector support |
| Authentication | Django Authentication (email-based login) |
| Static/Serving | WhiteNoise, Gunicorn |
| Extra Libraries | Pillow, Requests |

## Roles and Demo Login Credentials

| Role | Email | Password |
|---|---|---|
| Admin/HOD | Create with `python manage.py createsuperuser` | Set during creation |
| Staff | `staffone@staff.com` | `staffone` |
| Student | `studentone@student.com` | `studentone` |

## Key Features

- Multi-role login: Admin/HOD, Staff, Student
- Student and staff management
- Course, subject, and academic session management
- Attendance tracking and monitoring
- Student result management
- Leave application and approval flow
- Feedback and notification modules
- Profile management and password reset

## Run Locally

```bash
# 1) Clone
git clone <your-repository-url>
cd College-ERP-main

# 2) (Optional) Create virtual environment
python -m venv .venv
.venv\Scripts\activate

# 3) Install dependencies
pip install -r requirements.txt

# 4) Migrate database
python manage.py migrate

# 5) Start server
python manage.py runserver
```

Open: `http://127.0.0.1:8000/`

## Screenshots

- `Showcase/Screenshot_01.png`
- `Showcase/Screenshot_02.png`
- `Showcase/Screenshot_03.png`
- `Showcase/Screenshot_04.png`

## License

This project is licensed under the MIT License. See `LICENSE` for details.
