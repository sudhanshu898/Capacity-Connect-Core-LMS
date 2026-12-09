# Capacity Connect — Core LMS

Capacity Connect is a Django-based learning management system (LMS) for digital capacity building. It brings course delivery, learner progress, competency tracking, interactive practice, peer learning, and a knowledge hub into one web application.

## Project location

- **GitHub:** [sudhanshu898/Capacity-Connect-Core-LMS](https://github.com/sudhanshu898/Capacity-Connect-Core-LMS)
- **Local path used for development:** `C:\Users\Sudanshu\Downloads\Django Final Project (2)\Django Final Project`
- **Django project package:** `capacity_connect/`
- **Main application:** `core_lms/`

To clone the repository to another computer:

```powershell
git clone https://github.com/sudhanshu898/Capacity-Connect-Core-LMS.git
cd Capacity-Connect-Core-LMS
```

## Features

- Learner registration, login, logout, and profile settings
- Course catalog, course details, enrollment, and a module-based course player
- Instructor course creation and learning module management
- Module completion and learner progress tracking
- Interactive quizzes with questions, choices, attempts, and results
- Scenario-based labs with learner submissions, validation, feedback, and XP
- Competency matrix and career-track recommendations
- Peer network, learner profiles, and following
- Study notes and a searchable knowledge hub with articles
- Certificates with individual certificate pages
- Django admin for managing application data
- SQLite for local development; optional MySQL and PostgreSQL configuration
- Docker Compose, a production-oriented Docker image, and Render deployment configuration
- GitHub Actions checks for linting, Django checks, tests, and Docker configuration

## Technology

- Python 3.11
- Django 5.0–5.1
- SQLite by default; PostgreSQL through `DATABASE_URL`; optional MySQL through environment variables
- Gunicorn and WhiteNoise for serving the application and static files
- Docker / Docker Compose for container-based development

## Run locally on Windows

Open PowerShell in the project directory:

```powershell
cd "C:\Users\Sudanshu\Downloads\Django Final Project (2)\Django Final Project"
```

Create and activate a virtual environment, then install dependencies:

```powershell
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell prevents environment activation, either allow it for the current terminal with `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` or run the commands using the virtual environment directly:

```powershell
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

Apply database migrations and start the development server:

```powershell
python manage.py migrate
python manage.py runserver
```

Open <http://127.0.0.1:8000/> in a browser. The default local configuration uses SQLite and Django's development server.

### Optional demo data

The seed script creates demonstration learning content and sample accounts. Run it after migrations if you want sample data:

```powershell
python seed_data.py
```

The script is designed to be repeatable, but it creates demo users and content. Review `seed_data.py` before using it with an existing or production database. Do not rely on demo account credentials for real accounts.

### Optional administrator account

Create a separate administrator account for the Django admin:

```powershell
python manage.py createsuperuser
```

Then visit <http://127.0.0.1:8000/admin/>.

## Common commands

Run these from the repository root with the virtual environment activated:

| Command | Purpose |
| --- | --- |
| `python manage.py runserver` | Start the local Django development server |
| `python manage.py migrate` | Apply database migrations |
| `python manage.py makemigrations` | Create migrations after model changes |
| `python manage.py createsuperuser` | Create a Django admin account |
| `python manage.py test` | Run the automated Django test suite |
| `python manage.py check` | Run Django configuration checks |
| `python manage.py collectstatic --noinput` | Collect static assets for deployment |
| `python seed_data.py` | Add or update demonstration data |
| `flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics` | Check for critical Python syntax and name errors |

After changing a model, create and apply migrations:

```powershell
python manage.py makemigrations
python manage.py migrate
```

## Application URLs

| URL | Description |
| --- | --- |
| `/` | Learner dashboard |
| `/catalog/` | Browse published courses |
| `/courses/new/` | Create a course (authenticated user) |
| `/courses/<course_id>/` | Course details |
| `/courses/<course_id>/enroll/` | Enroll in a course |
| `/courses/<course_id>/player/` | Course learning player |
| `/courses/<course_id>/modules/<module_id>/complete/` | Mark a module complete |
| `/courses/<course_id>/modules/<module_id>/quiz/` | Submit a module quiz |
| `/courses/<course_id>/modules/<module_id>/lab/` | Submit a module lab |
| `/courses/<course_id>/modules/<module_id>/note/` | Add a study note |
| `/competency/` | Competency matrix |
| `/certificates/<cert_code>/` | View a certificate |
| `/network/` | Peer network |
| `/peers/<username>/` | View a peer profile |
| `/profile/settings/` | Update learner profile and preferences |
| `/hub/` | Knowledge hub |
| `/hub/new/` | Create a knowledge article (authenticated user) |
| `/register/`, `/login/`, `/logout/` | Account actions |
| `/admin/` | Django administration |
| `/health/` | Deployment health check |

Some course, profile, and learning actions require a signed-in user. Instructor/evaluator-only actions are permission-checked by the application.

## Project structure

```text
capacity_connect/              Django project settings, root URLs, WSGI and ASGI
core_lms/                      LMS models, views, forms, services, tests and migrations
templates/core_lms/            Django HTML templates for LMS pages
static/                        Optional source static assets (if present)
staticfiles/                   Collected static files; generated and not committed
seed_data.py                   Repeatable demonstration-data script
requirements.txt               Python dependencies
manage.py                      Django management entry point
Dockerfile                     Web application container definition
docker-compose.yml             Local web + MySQL orchestration
render.yaml                    Render web service and PostgreSQL configuration
build.sh                       Render build steps
.github/workflows/             GitHub Actions CI pipeline
```

### Main data models

The `core_lms` app defines courses, modules, quizzes, questions and choices, enrollments, competency scores, career tracks, learner profiles, peer follows, module progress, quiz attempts, lab challenges and submissions, notes, certificates, and knowledge articles.

## Database and configuration

The application selects a database in this order:

1. `DATABASE_URL` — PostgreSQL or another URL supported by `dj-database-url`
2. `USE_MYSQL=True` — MySQL, configured with `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_HOST`, and `MYSQL_PORT`
3. Otherwise — SQLite at `db.sqlite3` (the default for local development)

For local overrides, create a `.env` file in the project root. It is ignored by Git; do not commit secrets. Common settings include:

```dotenv
DJANGO_SECRET_KEY=replace-with-a-long-random-secret
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
```

Use `DEBUG=False`, a unique secret key, restricted `ALLOWED_HOSTS`, and a properly secured production database in a real deployment. Never use development or sample credentials for a public service.

## Docker Compose

With Docker Desktop installed and running, start the local web app and MySQL database from the project root:

```powershell
docker compose up --build
```

Open <http://localhost:8000/>. The Compose service waits for MySQL, applies migrations, seeds demo data, and starts Gunicorn. Stop the services with `Ctrl+C`; remove the containers with:

```powershell
docker compose down
```

The checked-in Compose file is intended for local evaluation, not public production use. Review it and replace its example credentials and development settings before use; do not expose its database port or use its defaults on a public server.

To build only the web image:

```powershell
docker build -t capacity-connect .
```

## Deploying to Render

The repository includes `render.yaml` and `build.sh` for a Render web service with PostgreSQL. Connect the GitHub repository to Render and deploy using the Blueprint configuration. The build script installs dependencies, collects static files, applies migrations, and loads demonstration data.

The configuration expects Render to provide `DATABASE_URL`; it generates `DJANGO_SECRET_KEY` and sets `DEBUG=False`. Before production use, review whether loading demo data during every build is appropriate, restrict `ALLOWED_HOSTS` to the intended hostname, and verify database backups and account credentials.

## Tests and continuous integration

Run tests and project checks locally:

```powershell
python manage.py check
python manage.py test
```

GitHub Actions runs on pushes to `main`, `master`, and `develop`, and on pull requests targeting `main` or `master`. It installs the requirements, performs Flake8 checks, runs Django checks and tests, builds the Docker image, and validates the Compose configuration.

## Additional project documents

- `Capacity_Connect_Django_Handoff_Guide.docx` — project handoff guide
- `Django_SRS_Report_Content.md` — software requirements specification content

## Security and production notes

- Keep `.env`, private keys, database files, and credentials out of Git.
- Use a unique production `DJANGO_SECRET_KEY`; never publish it in this README or source control.
- Set `DEBUG=False` and configure `ALLOWED_HOSTS` for the deployed domain.
- Change any sample/demo passwords and disable unused demo accounts before public deployment.
- The included Docker Compose configuration has local-evaluation defaults; do not deploy those defaults to a public service.
