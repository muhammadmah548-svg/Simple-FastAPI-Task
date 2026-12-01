# Sample FastAPI Task App

A small FastAPI web app with four pages and a task manager. The project is contained in `main.py` and uses Jinja2 templates rendered directly in Python.

## Features

- Home page with project navigation
- Add, complete, and delete tasks
- About page with project details
- Contact form with an in-memory message inbox
- Interactive API documentation through FastAPI

## Pages

- `/` - Home
- `/tasks` - Task manager
- `/about` - About
- `/contact` - Contact form
- `/docs` - Interactive Swagger API documentation
- `/redoc` - ReDoc API documentation

## Requirements

- Python 3.8 or later
- `pip`

## Setup

Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install the dependencies:

```powershell
pip install -r requirements.txt
```

## Run the application

```powershell
uvicorn main:app --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in a browser.

## Project structure

```text
main.py          FastAPI application and inline HTML templates
requirements.txt Python dependencies
README.MD        Project documentation
```

## Task and message storage

Tasks and contact messages are stored in Python lists in memory. They reset whenever the server restarts. No database configuration is required.
