# HireSync – Smart Job Application & Resume Matching Platform

HireSync is a Django REST Framework-based job application and resume matching platform designed to simplify the recruitment process. It connects candidates and recruiters through role-based access, job management, resume processing, job recommendations, and application tracking.

The platform allows candidates to manage their profiles, upload resumes, discover relevant job opportunities, and track applications. Recruiters can manage job postings and handle candidate applications.

## Key Features

### Authentication & Authorization

- Custom Django user model.
- JWT-based authentication.
- Role-based access control for candidates and recruiters.
- Protected API endpoints.

### Candidate Management

- Candidate profile management.
- Resume upload and management.
- Resume text extraction using PyMuPDF.
- Candidate-specific job recommendations.

### Job Management

- Create and manage job postings.
- Browse available job opportunities.
- Search, filter, and sort job listings.
- Job recommendations based on candidate information.

### Resume Processing & Matching

- Extract text from uploaded PDF resumes.
- Identify relevant skills from resume content.
- Match candidate skills with job requirements.
- Generate relevant job recommendations.

### Application Management

- Apply for available jobs.
- Manage job applications.
- Track application progress.
- Update application statuses, including shortlisted candidates.

### Recruiter Management

- Recruiter account and profile management.
- Manage job postings.
- Review candidate applications.

## Technology Stack

| Category          | Technologies           |
| ----------------- | ---------------------- |
| Language          | Python                 |
| Backend Framework | Django 5.2.18          |
| API Framework     | Django REST Framework  |
| Database          | PostgreSQL 16          |
| Authentication    | JWT (Simple JWT)       |
| PDF Processing    | PyMuPDF                |
| Filtering         | Django Filter          |
| Containerization  | Docker, Docker Compose |
| Version Control   | Git, GitHub            |

## Project Architecture

```text
HireSync/
│
├── accounts/          # Custom user model and authentication
├── applications/      # Job application management
├── candidates/        # Candidate profile management
├── config/            # Django project configuration
├── jobs/              # Job posting and recommendations
├── recruiters/        # Recruiter management
├── resumes/           # Resume upload and processing
│
├── docker-compose.yml # PostgreSQL container configuration
├── manage.py
├── .gitignore
└── README.md
```

## API Structure

All application APIs are organized under the `/api/v1/` prefix.

| Module         | API Base Path           |
| -------------- | ----------------------- |
| Authentication | `/api/v1/auth/`         |
| Candidates     | `/api/v1/candidate/`    |
| Recruiters     | `/api/v1/recruiter/`    |
| Jobs           | `/api/v1/jobs/`         |
| Resumes        | `/api/v1/resumes/`      |
| Applications   | `/api/v1/applications/` |

The project uses JWT authentication for protected API requests.

## Getting Started

### Prerequisites

Make sure you have installed:

- Python 3.11+
- PostgreSQL 16 (or Docker)
- Git
- Docker Desktop (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/patelbhargav16/HireSync.git

cd HireSync
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

Install the required packages:

```bash
pip install Django==5.2.18 djangorestframework djangorestframework-simplejwt django-filter django-cors-headers pymupdf psycopg[binary] python-dotenv
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
DB_NAME=hiresync_db
DB_USER=hiresync_user
DB_PASSWORD=hiresync_password
DB_HOST=localhost
DB_PORT=5432
```

Configure a secure Django `SECRET_KEY` through environment variables before deployment. Never commit production secrets.

### 5. Start PostgreSQL Using Docker

```bash
docker compose up -d
```

Check the running container:

```bash
docker ps
```

The Docker Compose configuration starts PostgreSQL 16 and creates the `hiresync_db` database.

### 6. Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Create a Superuser

```bash
python manage.py createsuperuser
```

### 8. Start the Development Server

```bash
python manage.py runserver
```

The backend will be available at:

```text
http://127.0.0.1:8000/
```

Django Admin:

```text
http://127.0.0.1:8000/admin/
```

## Example API Workflow

A typical candidate workflow:

1. Register and authenticate using the authentication APIs.
2. Create or update a candidate profile.
3. Upload a PDF resume.
4. Process the resume and extract relevant skills.
5. Retrieve recommended job opportunities.
6. Apply for suitable jobs.
7. Track application status.

A typical recruiter workflow:

1. Register and authenticate as a recruiter.
2. Manage recruiter profile information.
3. Create and manage job postings.
4. Review candidate applications.
5. Manage application statuses.

## Development & Testing

Run the Django development server:

```bash
python manage.py runserver
```

Run automated tests:

```bash
python manage.py test
```

## Future Improvements

- Advanced resume-to-job matching algorithms.
- Semantic search using NLP and embeddings.
- AI-powered resume analysis.
- Email notifications for application updates.
- Recruiter analytics dashboard.
- Cloud deployment using AWS.
- Automated CI/CD pipeline.

## Author

**Bhargav Patel**

Python Backend Developer

- GitHub: [@patelbhargav16](https://github.com/patelbhargav16)
- LinkedIn: [Bhargavpatel1608](https://linkedin.com/in/bhargavpatel1608/)

---

*HireSync – Connecting Talent with Opportunities.*
