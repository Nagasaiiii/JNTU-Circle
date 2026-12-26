# JNTU Circle

A full-stack academic resource and student portal for JNTU engineering students, built with React, Vite, Express, and MongoDB.

## Features

- **Study Materials & Notes**: Browse, search, upload, and view PDF notes, previous question papers, lab programs, and R23 syllabus resources by branch and semester.
- **SGPA / CGPA Calculator**: Built-in grade and GPA calculator for students.
- **Notifications & Updates**: Academic notifications and announcements feed.
- **JNTU AI Chatbot**: Integrated chatbot interface for branch and subject queries.
- **Authentication & Profiles**: Student registration, login, password reset, and author/student profile pages with JWT authentication.
- **Admin / Resource Management**: Role-based dashboard for managing uploaded materials, notifications, and users.

## Tech Stack

- **Frontend**: React 19, Vite 8, React Router 7, Tailwind CSS 4, Framer Motion, Axios
- **Backend**: Node.js, Express 5, Mongoose (MongoDB), JSON Web Tokens (JWT), bcryptjs, Multer, EmailJS
- **Testing & Linting**: Vitest, Oxlint (frontend); Node built-in test runner (backend)

## How to Install and Run

### Prerequisites

- Node.js (v18+ recommended)
- MongoDB instance (local or MongoDB Atlas)

### 1. Backend Setup

```bash
cd andhra-circle-backend
npm install
cp .env.example .env
# Edit .env and set MONGO_URI, JWT_SECRET, and other environment variables
npm run dev
```

### 2. Frontend Setup

```bash
cd andhra-circle-frontend
npm install
npm run dev
```

## Folder Structure

```text
New-project/
├── andhra-circle-frontend/   # React + Vite frontend application
├── andhra-circle-backend/    # Express + MongoDB REST API
├── andhra-circle-landing/    # Landing page assets
├── docs/                     # Project documentation
├── docker-compose.yml        # Docker Compose configuration
└── README.md
```

## Screenshots

Add screenshots in `/screenshots`

## Team

- **Jaswanth** (Team Leader)
- **Bandi Bharath**
- **Nagasai G**

**My contribution (Nagasai G):** I am developer of JNTU Circle.

Built as a team project with the full commit history preserved.
