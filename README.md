# Our Saviour Community Garden

A full-stack web application for Our Saviour Community Garden, supporting public information, volunteer coordination, donations, and admin event scheduling.

## Table of Contents

- [Project Structure](#project-structure)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Setup & Installation](#setup--installation)
- [Usage](#usage)
- [Database Schema](#database-schema)
- [Docker Usage](#docker-usage)
- [License](#license)

---

## Project Structure

```
.
├── backend/           # FastAPI backend (Python)
├── login/             # Admin ReactJS dashboard (event management)
├── www/               # Public ReactJS website
├── sql/               # Database initialization scripts
├── Dockerfile.*       # Docker build files
├── docker-compose.yml # Multi-service orchestration
├── default.conf       # Nginx config
└── README.md
```

## Features

### Public Website (`www/`)
- Home, About, Gallery, Portfolio, Calendar, Donate, Volunteer pages
- Responsive design with Tailwind CSS
- Gallery and Portfolio with image preloading and lazy loading
- Calendar view for garden hours/events (read-only)

### Admin Dashboard (`login/`)
- Secure login (JWT-based authentication)
- Admin calendar for adding, editing, deleting events
- Dashboard with logout functionality

### Backend (`backend/`)
- FastAPI REST API
- Endpoints for authentication, user info, event CRUD
- CORS enabled for frontend communication
- Uses MySQL database

### Database (`sql/init.sql`)
- Users table for authentication
- Schedules table for event management
- Sample data included

## Tech Stack

- **Frontend:** ReactJS, Tailwind CSS, React Router, MUI, react-icons
- **Backend:** FastAPI, aiomysql, JWT, python-dotenv
- **Database:** MySQL
- **Containerization:** Docker, Docker Compose, Nginx

## Setup & Installation

### Prerequisites
- Docker & Docker Compose installed

### Steps

1. **Clone the repository**
	```sh
	git clone <repo-url>
	cd OurSaviourCommunityGarden
	```

2. **Start all services**
	```sh
	docker-compose up --build
	```
	- Public site: [http://localhost:3000](http://localhost:3000)
	- Admin dashboard: [http://localhost:3001](http://localhost:3001)
	- FastAPI backend: [http://localhost:8000](http://localhost:8000)
	- MySQL: [localhost:3306](localhost:3306)

3. **Database**
	- Automatically initialized via `sql/init.sql`
	- Credentials set in `backend/.env`

## Usage

- **Public site:** Browse garden info, events, gallery, donation and volunteer details.
- **Admin dashboard:** Log in with a user from the database, manage calendar events.

## Database Schema

See `sql/init.sql` for table definitions:

- `users(id, username, password)`
- `schedules(id, schedule_date, schedule_description, schedule_header, user_id)`

## Docker Usage

- **Build and run all services:**  
  `docker-compose up --build`
- **Stop services:**  
  `docker-compose down`

## License

MIT License. See `LICENSE` for details.

---
