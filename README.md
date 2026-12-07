# Django Portal Lab (Week 14)

The Django Portal Lab is a simple multi-page website created using Django. This project demonstrates how to use Django Template Language (DTL), especially template inheritance using `{% extends %}` and `{% block %}`. It also shows how to connect static files, such as CSS, using `{% load static %}` and `{% static %}`.

## Project Structure

The project is divided into different folders and files to keep everything organized.

- `myproject/` – Contains the main Django settings and URL configuration.
- `portal/` – Contains the main application files, including views and URL routes.
- `templates/` – Stores the HTML pages, including `base.html`, `home.html`, and `about.html`.
- `static/css/` – Contains the custom CSS file (`style.css`) used to design the website.
- `.gitignore` – Prevents unnecessary files, such as the virtual environment, cache files, and local database, from being uploaded to GitHub.

## Setup and Run

Follow these steps to set up and run the Django project on your computer.

**1. Open the project folder and activate the virtual environment**

Open your terminal inside the `django_portal_lab` folder and activate your virtual environment.

- **Windows (PowerShell):**
  ```powershell
  .\venv\Scripts\Activate.ps1
  ```

- **macOS / Linux:**
  ```bash
  source venv/bin/activate
  ```

**2. Install Django and prepare the database**

Install Django and apply the database migrations:

```bash
pip install django
python manage.py migrate
```

**3. Start the development server**

Run this command to launch the Django website:

```bash
python manage.py runserver
```

**4. Open the website**

Once the server is running, open your browser and visit the following pages:

- **Home Page:** http://127.0.0.1:8000/
- **About Page:** http://127.0.0.1:8000/about/

You can now explore both pages and see how the Django templates and custom CSS work together.
