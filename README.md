# Django Employee Management System

A simple Employee Management System built with Django.

## Features
- Employee CRUD (create, view, update, delete)
- User authentication (login/logout) with protected views
- SQLite database
- Django views, URL routing, and HTML/CSS templates

## Setup

```bash
pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Then open http://127.0.0.1:8000/ in your browser.

## Project structure

```
employee_project/
├── employee_project/       # project settings, urls, wsgi/asgi
├── employees/               # app: models, views, forms, templates, static
│   ├── templates/employees/
│   └── static/css/
├── manage.py
└── requirements.txt
```
