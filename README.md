# Task Manager API with Frontend

A task management application built using Django REST Framework and Vanilla JavaScript.

## Features

* User registration and login using token authentication
* Create, view, update, and delete tasks
* Task filtering and statistics
* Automated API testing
* Frontend integration using HTML, Bootstrap, and JavaScript

## Technologies Used

* Python
* Django
* Django REST Framework
* SQLite
* HTML
* Bootstrap 5
* JavaScript
* Postman
* Git & GitHub

## Project Structure

* `config/` — Django project configuration
* `tasks/` — Task management app
* `accounts/` — Authentication APIs
* `frontend/` — Frontend UI (`index.html`)

## Installation

1. Clone repository
2. Create virtual environment
3. Install dependencies:

pip install -r requirements.txt

4. Run migrations:

python manage.py migrate

5. Start server:

python manage.py runserver

6. Open frontend:

frontend/index.html

## API Endpoints

* `/api/auth/register/`
* `/api/auth/login/`
* `/api/tasks/`
* `/api/tasks/stats/`

## Testing

Run automated tests:

python manage.py test
