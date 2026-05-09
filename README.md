# Task-Management-Application
Task Management Application is a full-stack web app used to create, update, delete, and track tasks. It includes user login/authentication, task CRUD operations, responsive UI for mobile and desktop, and optional real-time updates using WebSockets. This project helps learn API integration, database handling, and full-stack development.
# TaskFlow — Full-Stack Task Management App

A production-ready task manager with Node.js/Express backend, PostgreSQL database, and vanilla HTML/CSS/JS frontend.

## Tech Stack
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Backend**: Node.js, Express.js
- **Database**: PostgreSQL
- **Auth**: JWT (JSON Web Tokens) + bcrypt password hashing

## Project Structure
\`\`\`
taskflow/
├── backend/
│   ├── db/
│   │   ├── index.js          # PostgreSQL connection pool
│   │   └── schema.sql        # Database setup script
│   ├── middleware/
│   │   └── auth.js           # JWT authentication middleware
│   ├── routes/
│   │   ├── auth.js           # /api/auth/login, /register
│   │   └── tasks.js          # /api/tasks CRUD
│   ├── .env.example          # Copy to .env and fill in values
│   ├── package.json
│   └── server.js             # Express app entry point
└── frontend/
    ├── css/
    │   └── style.css
    ├── js/
    │   ├── api.js            # API fetch helpers
    │   └── app.js            # UI logic
    └── index.html
\`\`\`

## API Endpoints
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/auth/register | No | Register new user |
| POST | /api/auth/login | No | Login, returns JWT |
| GET | /api/tasks | Yes | Get all your tasks |
| POST | /api/tasks | Yes | Create a task |
| PUT | /api/tasks/:id | Yes | Update a task |
| DELETE | /api/tasks/:id | Yes | Delete a task |
