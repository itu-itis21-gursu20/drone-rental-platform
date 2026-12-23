# Drone Rental Platform

![Drone Rental Platform — Django views, rental models, PostgreSQL and administration](docs/images/project-overview.png)

A Django web application for browsing rental drones, creating and updating bookings, tracking personal rentals, and managing drone inventory through Django administration.

[Features](#features) · [Screenshots](#screenshots) · [Architecture](#architecture) · [Getting started](#getting-started) · [Testing](#testing)

## Overview

The project demonstrates a complete server-rendered rental workflow built around Django applications, URL routing, forms, ORM models, and a PostgreSQL database. It separates account-related views from drone and rental operations.

## Features

| User workflow | Implemented functionality |
| --- | --- |
| User accounts | Registration, login, and logout views using Django authentication forms. |
| Drone catalog | List drones and search by brand, model, or category. |
| Rental booking | Select a drone and an end date; create a rental and update its rental status. |
| Rental history | View rentals associated with the current user. |
| Rental changes | Edit rental dates or delete a rental through confirmation views. |
| Administration | Manage drone and rental records using Django admin, with search and filters. |

## Screenshots

These images show the existing application running locally.

| Drone catalog | Rental confirmation |
| --- | --- |
| [![Drone list with rental actions](screenshots/home.png)](screenshots/home.png) | [![Rental form with end date and confirmation](screenshots/rent_page.png)](screenshots/rent_page.png) |

| Personal rental history | Django inventory administration |
| --- | --- |
| [![Personal rentals with update and delete actions](screenshots/my_rentals.png)](screenshots/my_rentals.png) | [![Django admin drone list and filters](screenshots/admin_drones.png)](screenshots/admin_drones.png) |

## Technology stack

| Layer | Technology |
| --- | --- |
| Backend framework | Python, Django (settings generated with version 5.0.4) |
| Data access | Django ORM and migrations |
| Database | PostgreSQL |
| User interface | Django templates, HTML, CSS, Bootstrap 4.5 references |
| Accounts | Django authentication forms and built-in `User` model |
| Administration | Django Admin |
| Tests | Django `TestCase` |

## Architecture

```mermaid
flowchart LR
    User[Web browser] --> URLs[Django URL dispatcher]
    URLs --> Users[Users app views and forms]
    URLs --> Drones[Drones app views]
    Users --> Auth[Django authentication]
    Auth --> ORM[Django ORM]
    Drones --> ORM
    ORM --> DB[(PostgreSQL)]
    Users --> Templates[Django templates]
    Drones --> Templates
    Templates --> User
    Admin[Django admin] --> ORM
```

### Entity relationships

```mermaid
erDiagram
    USER ||--o{ RENTAL : books
    DRONE ||--o{ RENTAL : rented_as
    USER {
        int id PK
        string username
        string email
    }
    DRONE {
        int id PK
        string brand
        string model
        float weight
        string category
        boolean is_rented
    }
    RENTAL {
        int id PK
        int drone_id FK
        int renter_id FK
        datetime start_time
        datetime end_time
    }
```

### Rental creation flow

```mermaid
sequenceDiagram
    participant Browser
    participant View as rent_drone view
    participant ORM as Django ORM
    participant DB as PostgreSQL
    Browser->>View: POST rental end date
    View->>ORM: Retrieve selected drone
    ORM->>DB: Query drone
    View->>ORM: Save rental for current user
    ORM->>DB: Insert rental record
    View->>ORM: Set drone.is_rented true
    ORM->>DB: Update drone
    View-->>Browser: Redirect to personal rentals
```

## Project structure

```text
drone-rental-platform/
├── manage.py
├── berkay/                    # Django settings, URLs and ASGI/WSGI entry points
├── users/
│   ├── forms.py               # Registration and login forms
│   ├── views.py               # Account-related views
│   └── templates/             # Account HTML pages
├── drones/
│   ├── models.py              # Drone and Rental models
│   ├── views.py               # Catalog and rental operations
│   ├── admin.py               # Administration configuration
│   ├── migrations/           # Database schema migrations
│   ├── templates/             # Catalog and rental pages
│   └── tests.py               # Model and view tests
└── screenshots/               # Existing application screenshots
```

## Application routes

| Route | Purpose |
| --- | --- |
| `/` | Redirect to the users login page. |
| `/users/signup/` | User registration. |
| `/users/login/` | User login. |
| `/users/logout/` | Logout view. |
| `/drones/drones/` | Drone catalog and search. |
| `/drones/rent/<drone_id>/` | Show and submit a rental form. |
| `/drones/my-rentals/` | Current user's rental list. |
| `/drones/rentals/update/<rental_id>/` | Edit rental dates. |
| `/drones/rentals/delete/<rental_id>/` | Confirm and remove a rental. |
| `/admin/` | Django administration. |

## Getting started

### Prerequisites

- Python 3.10 or newer
- PostgreSQL running locally or in a development environment

```bash
git clone https://github.com/itu-itis21-gursu20/drone-rental-platform.git
cd drone-rental-platform
python -m venv .venv
```

Activate the virtual environment.

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

The repository does not contain a dependency manifest. Install the Django version recorded in the settings and a PostgreSQL driver for local reproduction.

```bash
python -m pip install "Django==5.0.4" "psycopg[binary]"
```

Create a local PostgreSQL database and configure the `DATABASES` section in [`berkay/settings.py`](berkay/settings.py) with your own database name, host, port, username and password. Use disposable local credentials and a local Django secret key.

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open `http://127.0.0.1:8000/admin/` and add a demo drone after signing in with the local admin account. Then open `http://127.0.0.1:8000/users/login/` to explore the user rental workflow.

## Testing

```bash
python manage.py test
```

The [`drones/tests.py`](drones/tests.py) suite checks model creation, URL accessibility and template selection. The configured PostgreSQL user needs permission to create a test database.

## Further development

- Extend view-level authentication and rental ownership checks throughout the rental workflow.
- Add booking-window validation and transaction-safe handling of overlapping reservations.
- Improve logout redirects and form validation, and expand automated tests for the account and rental flows.
- Add a reproducible dependency manifest and environment-based database settings.

This implementation illustrates server-rendered application design, relational modeling, Django ORM usage, and administration workflows in a concrete rental domain.
