# Library Management System

A full-stack, backend-focused Library Management System built with FastAPI and PostgreSQL. It provides a web-based interface for managing library inventory, members, borrowing, returns, reservations, fines and staff operations.

The project emphasizes maintainable API design, database integrity, role-based authorization, automated testing, security and reproducible deployment using Docker Compose.

## Project Links

- **Live Application:** [Library Management System](https://library-management-frontend-cuc6.onrender.com/)
- **API Documentation:** [Swagger UI](https://library-management-system-gq50.onrender.com/docs)
- **Source Code:** [GitHub Repository](https://github.com/CodewithJD05/library-management-system)

## Features

| Module | Capabilities |
| --- | --- |
| Authentication | JWT access tokens, rotating refresh tokens, session management and logout |
| Staff Management | Super Admin, Admin and Librarian roles with role-based permissions |
| Inventory | Book records and individually managed physical book copies |
| Member Management | Member records, student and faculty categories, and account status |
| Circulation | Borrowing, returns, due dates and borrowing history |
| Reservations | FIFO reservation queue with time-limited book-copy holds |
| Fine Management | Category-based overdue fines, holiday-aware calculations and payment tracking |
| Notifications | Persistent email outbox, borrowing and return alerts, reservation alerts and scheduled reminders |
| Dashboard | Centralized interface for monitoring library operations |
| API and Data Integrity | REST endpoints, validation, database constraints, migrations and automated tests |

## Technology Stack

| Layer | Technology |
| --- | --- |
| Backend | Python, FastAPI, Uvicorn |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Database Migrations | Alembic |
| Authentication | JWT, Argon2, Refresh Token Rotation |
| Frontend | HTML, CSS, JavaScript |
| Web Server | NGINX |
| Containerization | Docker, Docker Compose |
| Testing | pytest, Postman |
| Version Control | Git, GitHub |
| Hosted Deployment | Render |
| Cloud Database | Neon PostgreSQL |

## System Architecture

The local Docker environment consists of three independently managed services:

```text
Browser
  |
  |-- localhost:5500 --> Frontend (NGINX :80)
  |
  |-- localhost:8000 --> Backend (FastAPI :8000)
                              |
                              +--> PostgreSQL (db:5432)
                                         |
                                         +--> Persistent Volume
```

Docker Compose creates a shared network for container communication. The backend connects to PostgreSQL using the service name `db`, while the frontend communicates with the backend through its published API port.

The PostgreSQL database does not require a published host port for container-to-container communication.

### Environment Isolation

| Component | Local Environment | Hosted Environment |
| --- | --- | --- |
| Backend | Dockerized FastAPI | Render |
| Frontend | Dockerized NGINX | Render |
| Database | PostgreSQL Container | Neon PostgreSQL |
| Credentials | Local environment variables | Hosted environment variables |
| Database Storage | Docker named volume | Cloud-managed storage |

Local development uses an independent PostgreSQL database, ensuring that development and testing do not affect the hosted database.

## Getting Started

The application supports two installation methods:

- Docker Compose — recommended.
- Manual installation using Python and PostgreSQL.

## Option 1: Docker Setup

### Prerequisites

- Git
- Docker Desktop
- Docker Compose
- Python for generating secure local credentials

Ensure Docker is running and ports `5500` and `8000` are available.

### 1. Clone the Repository

```bash
git clone https://github.com/CodewithJD05/library-management-system.git
cd library-management-system
```

### 2. Generate Environment Variables

Run the following command in Windows PowerShell from the project root:

```powershell
if (-not (Test-Path .env.docker)) {
    python -c "import secrets; print('LMS_DOCKER_DB_PASSWORD='+secrets.token_hex(24)); print('LMS_DOCKER_SECRET_KEY='+secrets.token_hex(32))" | Set-Content -Encoding ascii .env.docker
}
```

This creates a `.env.docker` file containing:

```dotenv
LMS_DOCKER_DB_PASSWORD=<generated hexadecimal password>
LMS_DOCKER_SECRET_KEY=<generated hexadecimal secret key>
```

Docker Compose uses these values to configure:

- PostgreSQL database credentials.
- Backend database connection URL.
- JWT signing secret.

The existing `.env` file is not required for Docker deployment.

On other operating systems, create `.env.docker` with independently generated secure hexadecimal values of 48 and 64 characters, respectively.

**Important:** Generate these credentials only once. Changing the database password after initialization requires a coordinated PostgreSQL credential update.

Never commit `.env.docker` to version control.

### 3. Validate Docker Compose Configuration

```bash
docker compose --env-file .env.docker config --quiet
```

This validates service definitions, YAML configuration and environment variable substitution without displaying resolved credentials.

### 4. Build Docker Images

```bash
docker compose --env-file .env.docker build
```

This builds the FastAPI backend and NGINX frontend images using their respective Dockerfiles.

### 5. Start PostgreSQL

```bash
docker compose --env-file .env.docker up -d db
```

This initializes the local PostgreSQL container and attaches persistent database storage.

### 6. Apply Database Migrations

```bash
docker compose --env-file .env.docker run --rm api alembic upgrade head
```

Alembic applies the existing migration history and creates the required database tables, indexes and constraints.

The database health check helps ensure PostgreSQL is ready before the migration container starts.

### 7. Start All Services

```bash
docker compose --env-file .env.docker up -d
```

Verify container status:

```bash
docker compose --env-file .env.docker ps
```

The application consists of three services:

| Service | Responsibility |
| --- | --- |
| frontend | Serves HTML, CSS and JavaScript using NGINX |
| api | Runs the FastAPI backend |
| db | Runs the PostgreSQL database |

### 8. Create the Initial Super Admin

```bash
docker compose --env-file .env.docker exec api python -m scripts.create_super_admin
```

Follow the prompts to create the initial Super Admin account.

This command should be executed once per newly initialized database.

The Super Admin credentials are separate from the PostgreSQL password and JWT signing secret.

### 9. Access the Application

| Service | URL |
| --- | --- |
| Frontend | http://localhost:5500 |
| Backend API | http://localhost:8000 |
| Swagger Documentation | http://localhost:8000/docs |
| ReDoc Documentation | http://localhost:8000/redoc |
| Health Check | http://localhost:8000/health |

The frontend and backend ports are bound to the local machine in the provided Docker Compose configuration.

## Docker Management Commands

Run these commands from the project root.

| Operation | Command |
| --- | --- |
| Start application | `docker compose --env-file .env.docker up -d` |
| Check container status | `docker compose --env-file .env.docker ps` |
| View application logs | `docker compose --env-file .env.docker logs --tail=100` |
| Monitor backend logs | `docker compose --env-file .env.docker logs -f api` |
| Stop containers | `docker compose --env-file .env.docker stop` |
| Remove containers | `docker compose --env-file .env.docker down` |
| Rebuild after code changes | `docker compose --env-file .env.docker up -d --build` |
| Apply migrations | `docker compose --env-file .env.docker run --rm api alembic upgrade head` |
| Monitor resource usage | `docker stats --no-stream` |

### Persistent Storage

PostgreSQL uses a named Docker volume called `postgres_data`.

Database records remain available when containers are stopped, removed or recreated using the same volume.

**Warning:** Running `docker compose down -v` removes the database volume and its stored data.

Persistent storage does not replace regular database backups.

### Updating the Containerized Application

For application updates that include database schema changes:

1. Back up the database.
2. Build the updated Docker images.
3. Apply pending Alembic migrations.
4. Start the updated services.
5. Verify application functionality.

Plan downtime if a migration is incompatible with the currently running backend.

## Option 2: Manual Local Setup

Use this method to run the application directly without Docker.

### Prerequisites

- Python
- PostgreSQL
- Git

Create a dedicated local PostgreSQL database and database user before proceeding.

Do not connect local development to the hosted Neon database.

### 1. Clone the Repository

```bash
git clone https://github.com/CodewithJD05/library-management-system.git
cd library-management-system
```

### 2. Create and Activate a Virtual Environment

Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```powershell
python -m pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file using `.env.example` as a reference.

```dotenv
DATABASE_URL=postgresql+psycopg://LOCAL_USER:LOCAL_PASSWORD@127.0.0.1:5432/LOCAL_DATABASE
SECRET_KEY=replace_with_a_secure_random_key
CORS_ORIGINS=["http://localhost:5500","http://127.0.0.1:5500"]
```

Replace the placeholders with your actual local PostgreSQL configuration.

Generate a secure signing key:

```powershell
python -c "import secrets; print(secrets.token_hex(32))"
```

Use the actual PostgreSQL port and URL-encode credentials if they contain reserved URL characters.

Never commit `.env` to GitHub.

The PostgreSQL container is not published to the host by default. Manual setup assumes a separately accessible local PostgreSQL server.

### 5. Apply Database Migrations

```powershell
alembic upgrade head
```

### 6. Create Super Admin

```powershell
python -m scripts.create_super_admin
```

### 7. Start the Backend

```powershell
uvicorn app.main:app --reload
```

### 8. Start the Frontend

Open a separate terminal and run:

```powershell
python -m http.server 5500 --bind 127.0.0.1 --directory frontend
```

Access the frontend at:

http://localhost:5500

The frontend automatically selects the local API when accessed through `localhost:5500` or `127.0.0.1:5500`.

Other domains use the hosted API URL configured in `frontend/js/config.js`.

Stop the Dockerized frontend and backend first if they occupy the same ports.

## Application Functionality

### Role-Based Access Control

| Role | Permissions |
| --- | --- |
| Super Admin | Manages administrators and performs authorized library operations |
| Admin | Manages librarians and performs authorized library operations |
| Librarian | Performs authorized library operations without staff administration access |

A partial unique database index permits at most one Super Admin.

The Super Admin cannot be modified, deleted or deactivated through the staff API.

Administrators cannot administer other Admin accounts.

### Authentication and Session Management

The application implements:

- Secure password hashing.
- JWT access tokens.
- Rotating refresh tokens.
- Session management and revocation.
- Logout and logout-all functionality.
- Role-based authorization.
- Active-account validation.

Access tokens expire after 30 minutes by default.

Refresh tokens have a default seven-day session lifetime and are stored as SHA-256 hashes rather than raw token values.

### Authentication Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/auth/login` | Authenticate and issue access and refresh tokens |
| POST | `/auth/refresh` | Rotate refresh token and issue a new access token |
| POST | `/auth/logout` | Revoke the current session |
| POST | `/auth/logout-all` | Revoke all active sessions for the authenticated user |
| GET | `/auth/me` | Retrieve authenticated staff details |
| GET | `/auth/sessions` | Retrieve staff sessions |
| DELETE | `/auth/sessions/{session_id}` | Revoke a specific session |

The login endpoint accepts form-encoded `username` and `password`.

Refresh and logout endpoints accept a JSON body containing `refresh_token`.

The previous refresh token becomes invalid after successful rotation.

Protected endpoints require a valid bearer access token.

### Book and Inventory Management

- Book creation, modification and retrieval.
- Unique ISBN validation.
- Physical book-copy management.
- Individual barcode identification.
- Book-copy availability tracking.
- Database-level integrity constraints.

### Member Management

The application supports:

- Student members.
- Faculty members.
- Member information management.
- Account activation and deactivation.
- Borrowing and reservation history.

### Borrowing and Returns

The circulation workflow manages:

- Physical book-copy availability.
- Member eligibility.
- Borrowing and due dates.
- Book returns.
- Overdue fine calculation.
- Reservation allocation.

Database transactions and integrity constraints support consistent inventory and borrowing operations.

### Fine Management and Holiday Calendar

Default daily fine rates:

```dotenv
STUDENT_DAILY_FINE=10
FACULTY_DAILY_FINE=5
LIBRARY_TIMEZONE=Asia/Kolkata
```

Fines are calculated for completed 24-hour overdue periods.

Configured holidays are excluded based on the local date on which each overdue period ends.

Weekends are counted unless explicitly configured as holidays.

Previously assessed fines are not recalculated when holiday policies change.

Fine rates and holiday policies should be confirmed with library management before operational use.

### Reservation Management

The application implements a first-come-first-served reservation queue.

- Reservations are entered by staff for active members.
- Reservations are permitted when no physical copy is available for general borrowing.
- Returned or newly added copies can be allocated to the first waiting reservation.
- Reserved copies are held for 48 hours by default.
- Other members cannot borrow a copy during an active reservation hold.
- Expired reservation holds are released during relevant operations and by the scheduled reminder script.

## Email Notifications

The application includes a persistent email outbox for managing:

- Borrowing confirmations.
- Return confirmations.
- Reservation availability notifications.
- Due-date reminders.

Notifications are queued transactionally.

When SMTP is configured, the application attempts email delivery after API responses. Failed messages remain in the outbox for retry.

### SMTP Configuration

For manual or hosted environments, configure the following variables:

```dotenv
SMTP_HOST=smtp.your-provider.example
SMTP_PORT=587
SMTP_USERNAME=your-account@example.com
SMTP_PASSWORD=your-smtp-app-password
SMTP_FROM_EMAIL=your-account@example.com
SMTP_USE_TLS=true
REMINDER_DAYS_BEFORE=1
```

Use provider-issued SMTP credentials instead of your regular mailbox password.

The default Docker configuration does not inject SMTP settings into the backend container.

To enable email delivery in Docker, explicitly supply the SMTP settings through the API service environment configuration or a dedicated, ignored environment file configured for that service.

Adding SMTP values only to `.env.docker` does not automatically make them available inside the container.

Without SMTP configuration, notifications remain queued and no emails are delivered.

### Scheduled Reminders

For Docker:

```bash
docker compose --env-file .env.docker exec api python -m scripts.send_due_reminders
```

For manual installation:

```powershell
python -m scripts.send_due_reminders
```

Configure Windows Task Scheduler, cron or a hosted scheduled worker to execute the script daily.

The default Docker Compose configuration does not include an automated scheduler.

## Automated Testing

Install the dependencies in a Python virtual environment and run:

```powershell
pytest -q
```

The automated test suite covers:

- Authentication and authorization.
- Refresh token rotation.
- Session revocation.
- Staff permissions.
- Book and book-copy management.
- Member management.
- Borrowing and returns.
- Fine calculations.
- Reservations.
- Dashboard functionality.
- Notification queuing.
- Error handling.

Tests use an isolated SQLite database.

The runtime Dockerfile does not include the `tests/` directory. Run tests from the source checkout with the required local configuration.

SQLite tests do not establish PostgreSQL concurrency behavior or actual SMTP delivery reliability. These require separate integration testing.

## Scalability Considerations

The architecture separates the frontend, backend and database services, providing a foundation for independent service management and future scaling.

Existing scalability-oriented practices include:

- Database indexing.
- API pagination.
- SQLAlchemy connection pooling.
- Transaction management.
- Independent application services.
- Efficient static file serving through NGINX.
- Persistent database storage.
- Environment-based configuration.

### Resource Utilization

A local resource-usage assessment was performed using:

```bash
docker stats --no-stream
```

Recorded on 2 December 2026:

| Service | CPU Usage | Memory Usage |
| --- | ---: | ---: |
| NGINX Frontend | 0.00% | 11.40 MiB |
| FastAPI Backend | 0.30% | 84.40 MiB |
| PostgreSQL | 0.00% | 40.43 MiB |
| **Total** | **0.30%** | **136.23 MiB** |

These measurements represent a point-in-time local resource snapshot, not a production benchmark or concurrent-user capacity measurement.

### Future Scalability

Depending on measured application requirements, potential improvements include:

- Horizontal scaling of backend instances.
- Load balancing.
- Optimized database connection management.
- Database performance monitoring.
- Caching frequently accessed data.
- Dedicated background workers.
- Concurrent-user load testing.

The current Docker Compose deployment uses a single backend instance with a fixed published port.

Horizontal scaling would require updated routing configuration, a load balancer or equivalent mechanism, appropriate database connection limits and performance validation.

Dockerization alone does not guarantee scalability.

## Security

The application incorporates security-oriented practices including:

- Password hashing using Argon2.
- JWT-based authentication.
- Refresh token rotation and revocation.
- Role-based access control.
- Environment-based credentials.
- Database integrity constraints.
- Input validation.
- CORS configuration.
- Local and hosted database isolation.
- Sensitive-file exclusion through `.gitignore` and `.dockerignore`.

### Security Guidelines

- Never commit `.env`, `.env.docker` or database credentials.
- Use strong and independent passwords and secret keys.
- Keep local and hosted database credentials separate.
- Avoid exposing PostgreSQL directly to the public internet.
- Maintain regular database backups.
- Enforce HTTPS in hosted environments.
- Review access controls before operational deployment.

The static frontend currently stores authentication tokens in `sessionStorage`.

For a public production rollout, enforce a suitable Content Security Policy, review third-party scripts and consider secure HttpOnly cookie-based refresh transport with appropriate CSRF protections.

## Upgrading an Existing Installation

The November 2026 update introduced:

- Super Admin permissions.
- Refresh token rotation and session management.
- Student and faculty member categories.
- Holiday-aware fine calculations.
- Reservation management.
- Persistent email notifications.

Existing members are assigned the `student` category during migration.

**Back up the database before upgrading.**

For manual installations:

```powershell
python -m pip install -r requirements.txt
alembic upgrade head
python -m scripts.create_super_admin
```

Run the Super Admin initialization only if the account does not already exist.

Existing Admin and Librarian accounts remain in place.

Do not reset the database, reinitialize Alembic or regenerate existing migrations.

For Docker installations, follow the migration procedure described in the Docker Management section.

## Deployment

The hosted application currently uses:

- Render for backend hosting.
- Render for frontend hosting.
- Neon PostgreSQL for cloud database management.

The local Docker deployment operates independently of the hosted environment.

Keep hosted frontend and backend versions compatible when deploying updates.

Docker Compose is currently configured for local application deployment rather than public production hosting.

## Project Status

The Library Management System is a practical portfolio project developed with an emphasis on:

- Maintainable backend architecture.
- RESTful API development.
- Database integrity and management.
- Authentication and authorization.
- Automated testing.
- Containerized application deployment.
- Environment isolation.
- Scalability-oriented design.

The core application, Docker integration, local functional validation, resource utilization assessment and project documentation have been completed.

## Current Limitations

Before production adoption with real library members:

- Confirm library-specific fine rates, holidays and reservation policies.
- Verify PostgreSQL concurrency behavior.
- Validate SMTP delivery with the intended provider.
- Configure automated reminder scheduling.
- Establish monitoring and backup procedures.
- Perform concurrent-user load testing.
- Review production security and secret management.
- Implement separate member authentication if public reservation self-service is required.

Production Docker deployment and advanced horizontal scaling remain outside the current implementation scope.