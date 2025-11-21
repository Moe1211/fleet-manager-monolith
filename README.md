# Fleet Manager Monolith

A comprehensive backend monolith application for managing fleet operations, built with Django.

## Tech Stack

- **Framework**: Django (Python)
- **Database**: PostgreSQL (recommended) / SQLite (development)
- **Architecture**: Monolithic backend with modular app structure

## Features

- User authentication and authorization
- Complex business logic and domain models
- Database migrations
- RESTful API endpoints
- Comprehensive testing suite

## Setup

### Prerequisites

- Python 3.9+
- pip
- virtualenv (recommended)

### Installation

1. Create and activate a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On macOS/Linux
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run migrations:
```bash
python manage.py migrate
```

4. Create a superuser:
```bash
python manage.py createsuperuser
```

5. Run the development server:
```bash
python manage.py runserver
```

## Project Structure

```
fleet-manager-monolith/
├── apps/              # Django applications
├── fleet_manager/     # Main project settings
├── manage.py          # Django management script
└── requirements.txt   # Python dependencies
```

## Development Workflow

This project follows conventional commits and uses feature branches:

- `feat/` - New features
- `fix/` - Bug fixes
- `refactor/` - Code refactoring
- `chore/` - Maintenance tasks

## License

MIT License - see LICENSE file for details.

