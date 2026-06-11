# DecodeLabs -- Project 2: Backend API Development

A backend REST API for the DecodeLabs Intern Registry, built with **Django** and **Django REST Framework**. Provides endpoints for managing intern registrations with input validation and data handling.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation and Setup](#installation-and-setup)
- [Running the Server](#running-the-server)
- [API Endpoints](#api-endpoints)
- [License](#license)

---

## Features

- **RESTful API** -- Full CRUD endpoints following REST conventions
- **ModelViewSet** -- Clean API design using Django REST Framework ViewSets and Routers
- **Input Validation** -- Server-side validation with custom email uniqueness checks
- **Search** -- Search interns by name or email via query parameters
- **Filtering** -- Filter interns by development track (Frontend, Backend, Full Stack)
- **Ordering** -- Sort results by name, creation date, or role
- **Serialization** -- JSON serialization and deserialization with DRF serializers
- **CORS Support** -- Cross-origin requests enabled for frontend integration

---

## Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Framework  | Django 5.2                          |
| API        | Django REST Framework               |
| Language   | Python 3                            |
| CORS       | django-cors-headers                 |

---

## Project Structure

```
decodelabs-project2/
├── backend/
│   ├── api/                        # API application
│   │   ├── __init__.py
│   │   ├── admin.py                # Admin registration
│   │   ├── apps.py                 # App configuration
│   │   ├── serializers.py          # DRF serializers with validation
│   │   ├── urls.py                 # API router configuration
│   │   └── views.py               # InternViewSet (GET/POST/PUT/PATCH/DELETE)
│   ├── backend_project/            # Django project configuration
│   │   ├── __init__.py
│   │   ├── settings.py             # Project settings
│   │   ├── urls.py                 # Root URL configuration
│   │   ├── wsgi.py                 # WSGI entry point
│   │   └── asgi.py                 # ASGI entry point
│   └── manage.py                   # Django management script
└── README.md                       # This file
```

---

## Prerequisites

- **Python 3.10+** -- [Download Python](https://www.python.org/downloads/)
- **pip** -- Python package manager (included with Python)

---

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Daddy113/decodelabs-project2.git
cd decodelabs-project2
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

- **Windows:** `venv\Scripts\activate`
- **macOS/Linux:** `source venv/bin/activate`

### 3. Install dependencies

```bash
pip install django djangorestframework django-cors-headers
```

### 4. Run migrations

```bash
cd backend
python manage.py migrate
```

---

## Running the Server

```bash
cd backend
python manage.py runserver
```

The API will be available at: `http://127.0.0.1:8000/api/interns/`

---

## API Endpoints

| Method   | Endpoint                     | Description                          |
|----------|------------------------------|--------------------------------------|
| `GET`    | `/api/interns/`              | List all interns (newest first)      |
| `POST`   | `/api/interns/`              | Register a new intern                |
| `GET`    | `/api/interns/{id}/`         | Retrieve a specific intern           |
| `PUT`    | `/api/interns/{id}/`         | Full update of an intern record      |
| `PATCH`  | `/api/interns/{id}/`         | Partial update of an intern record   |
| `DELETE` | `/api/interns/{id}/`         | Remove an intern record              |

### Query Parameters

| Parameter   | Example                            | Description                     |
|-------------|------------------------------------|---------------------------------|
| `search`    | `/api/interns/?search=alice`       | Search by name or email         |
| `ordering`  | `/api/interns/?ordering=name`      | Sort by name, created_at, or role |
| `role`      | `/api/interns/?role=Frontend`      | Filter by development track     |

### Sample Request

```bash
curl -X POST http://127.0.0.1:8000/api/interns/ \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe",
    "email": "jane@decodelabs.tech",
    "role": "Full Stack",
    "bio": "Passionate about backend API design."
  }'
```

---

## Key Skills Demonstrated

- Backend development and server-side logic
- API endpoint design (GET / POST / PUT / PATCH / DELETE)
- Handling user input and responses
- Data validation on the server side
- RESTful API concepts and conventions

---

## License

This project is part of the **DecodeLabs Full Stack Developer Program -- Batch 2026**.

---

<p align="center">
  <strong>DECODELABS</strong> // PROJECT 2 -- Backend API Development<br>
  Batch 2026
</p>
