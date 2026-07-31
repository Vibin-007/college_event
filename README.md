# College Event Management System

A dynamic, full-stack web application for managing college fest events, student registrations, payment processing, and administrative controls. Built with Django (Python), SQLite, HTML5, Vanilla JavaScript, and Custom CSS3.

---

## Features

### Student / Visitor Features
- Fest Landing Page: Displays event highlights, schedule breakdown, interactive hero section, and countdown.
- Event Showcase: Categorized event listing (Technical, Cultural, Workshop, Sports, Pro-Show, Start-Up) with live search and filtering.
- Online Event Registration: Dynamic category and event selection, real-time fee calculation, and payment method selection (Online / UPI / Offline).
- Student Authentication: Student account signup and login modal dialogs with persistent session / local storage.

### Admin Features
- Central Dashboard: Administrative hub for real-time metrics and overall system management.
- Category and Event Management: Create, edit, update, or remove event categories and individual events.
- Student Account Control: View registered students, edit profile details, or delete accounts.
- Registration Management: View, filter, edit, or purge student event registrations.
- System Settings Toggle: Control global rules (e.g. toggle mandatory student login requirement prior to event registration).

---

## Tech Stack

- Backend: Python 3.x, Django Web Framework
- Database: SQLite (db.sqlite3)
- Frontend: HTML5, Vanilla JavaScript, Custom CSS3 (Glassmorphism and Responsive Design)
- Fonts and Styling: Lucide Icons, FontAwesome, Google Fonts

---

## Project Structure

```
College_event/
├── README.md
└── webtech/
    ├── manage.py
    ├── db.sqlite3
    ├── webtech/                 # Django Project Settings & Routing
    │   ├── __init__.py
    │   ├── asgi.py
    │   ├── settings.py
    │   ├── urls.py
    │   └── wsgi.py
    └── webtechapp/              # Core Application Module
        ├── admin.py
        ├── apps.py
        ├── forms.py
        ├── models.py            # EventCategory, Event, Student, AdminUser, EventRegistration, Settings
        ├── urls.py              # Application Routing & API Endpoints
        ├── views.py              # View Controllers & REST API Logic
        ├── static/
        │   └── webtechstyles/
        │       ├── css/         # index.css
        │       └── JS/          # index.js, events2.js, scroll.js
        └── templates/
            └── webtechapp/      # index.html, eve.html, Reg.html, admin_dashboard.html, viewreg.html, edit_reg.html
```

---

## Quick Start and Setup Guide

### 1. Prerequisites
Ensure you have Python 3.8+ and pip installed on your machine.

### 2. Clone the Repository
```bash
git clone https://github.com/Vibin-007/College_event.git
cd College_event/webtech
```

### 3. Set Up Virtual Environment (Recommended)
```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 4. Install Dependencies
```bash
pip install django
```

### 5. Apply Database Migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Run the Development Server
```bash
python manage.py runserver
```
Navigate to `http://127.0.0.1:8000/` in your browser.

---

## Default Admin Credentials

Upon accessing the Admin Dashboard (`http://127.0.0.1:8000/admin-dashboard/`), default admin credentials are auto-initialized if no admin exists:

- Username: admin
- Password: 123

---

## API Endpoints Reference

| Endpoint | Method | Description |
|---|---|---|
| `/api/login/` | `POST` | Authenticates Student or Admin credentials |
| `/api/logout/` | `GET` | Flushes session and logs out user |
| `/api/categories/` | `GET`, `POST`, `PUT`, `DELETE` | CRUD endpoints for Event Categories |
| `/api/events/` | `POST`, `PUT`, `DELETE` | Operations for Events within categories |
| `/api/students/` | `GET`, `POST`, `PUT`, `DELETE` | Manage student user profiles |
| `/api/admins/` | `GET`, `POST`, `DELETE` | Admin account management |
| `/api/registrations/` | `GET`, `DELETE` | Fetch or remove event registrations |
| `/api/settings/` | `GET`, `POST` | Get/Set global configuration settings |

---

## License
This project is open source and available under the [MIT License](LICENSE).
