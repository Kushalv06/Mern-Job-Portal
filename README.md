# MERN Job Portal

A full-stack job board built with MongoDB, Express, React, and Node.js. It has separate portals and session-based authentication for **organizations** posting roles and **job seekers** browsing and applying to them.

**Live Demo:** https://mern-job-portal-olive-eta.vercel.app/ *(first request after idle may take ~20–30 seconds while the free-tier backend wakes up)*

## What It Does

**Organizations**
- Register, log in, and sign out (`/organization/register`, `/organization/login`)
- View recent posts on the dashboard (`/organization/dashboard`)
- Post jobs with title, description, location, type (`Full Time`, `Part Time`, `Contract`, `Internship`, `Hybrid`, `Remote`), and salary/stipend (`/organization/job/post`)
- View, edit, or delete posted jobs (`/organization/jobs`, `/organization/jobs/:jobId/edit`)
- Review applicants per posting and accept or reject pending applications (`/organization/jobs/:jobId/applicants`)

**Job Seekers**
- Register, log in, and sign out (`/jobseeker/register`, `/jobseeker/login`)
- Browse available jobs, inspect full descriptions in a modal, and apply (`/jobseeker/home`)
- Track submitted applications and their status (`Pending`, `Accepted`, `Rejected`) on `/jobseeker/jobs-applied`

**Auth & Sessions**
- Passwords hashed with `bcryptjs` via Mongoose pre-save hooks
- Cookie-based sessions stored in MongoDB using `express-session` and `connect-mongo`
- Role-checked API middleware (`checkAuth`, `requireOrganization`, `requireSeeker`)

## Tech Stack

- **Frontend:** React 19, React Router 7, Vite 8, Tailwind CSS 4, `react-toastify`, `date-fns`
- **Backend:** Node.js (ES modules), Express 5, `express-session`, `connect-mongo`, `bcryptjs`, `validator`, `cors`
- **Database:** MongoDB with Mongoose 9

## Project Structure

```text
Mern-Job-Portal/
├── client/
│   ├── src/
│   │   ├── API/            # Fetch wrappers & cold-start notice timer
│   │   ├── components/     # JobCard, JobForm, JobModal, ApplicantCard, auth forms
│   │   ├── layouts/        # Session-checked navbars for organizations & seekers
│   │   ├── pages/          # Home, organization/*, jobseeker/*
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env.example
│   ├── index.html
│   ├── package.json
│   ├── vercel.json
│   └── vite.config.js
└── server/
    ├── config/             # db.js
    ├── controllers/        # authcontrollers, orgjobcontrollers, seekerjobcontrollers
    ├── middleware/         # checkAuth, requireOrganization, requireSeeker
    ├── models/             # Organization, Seeker, Job, Application
    ├── routers/            # apiRouter, authRouter, orgRouter, seekerRouter
    ├── scripts/            # seedDatabase, clearDatabase, resetDatabase
    ├── .env.example
    ├── package.json
    └── server.js
```

## Local Setup

### 1. Clone the repo

```bash
git clone https://github.com/Kushalv06/Mern-Job-Portal.git
cd Mern-Job-Portal
```

### 2. Backend (`server/`)

```bash
cd server
npm install
```

Create `server/.env` (see `server/.env.example`):

```env
DB_URL_LINK=your_mongodb_connection_string
SESSION_SECRET=your_session_secret
PORT=8000
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

Start the server:

```bash
npm run dev      # development with nodemon
npm start        # production (node server.js)
```

Optional database scripts (from `server/`):

```bash
npm run db:seed    # inserts sample organizations, seekers, jobs, and applications (password: 1234)
npm run db:clear   # clears Organizations, Seekers, Jobs, Applications, and sessions
npm run db:reset   # clears and re-seeds the database
```

### 3. Frontend (`client/`)

```bash
cd client
npm install
```

Create `client/.env`:

```env
VITE_API_URL=http://localhost:8000
```

> Note: `client/.env.example` currently names the variable `VITE_API_DOMAIN`, while `client/src/API/*.js` reads `VITE_API_URL`. Set `VITE_API_URL` in `client/.env`.

Run or build the frontend:

```bash
npm run dev      # Vite dev server (http://localhost:5173)
npm run build    # production bundle in client/dist
npm run preview  # preview production build locally
npm run lint     # run ESLint
```

## API Routes

All routes are mounted under `/api`.

- **Auth (`/api/auth`)**
  - `POST /organization/register`, `POST /organization/login`, `POST /organization/signout`, `GET /organization/me`
  - `POST /jobseeker/register`, `POST /jobseeker/login`, `POST /jobseeker/signout`, `GET /jobseeker/me`
- **Organization (`/api/organization`, organization session required)**
  - `GET /jobs`, `GET /jobs/:jobId`, `POST /jobs`, `PATCH /jobs/:jobId/edit`, `DELETE /job/:jobid`
  - `GET /job/:jobId/applicants`, `PATCH /applications/:applicationId` (`{ "status": "accepted" | "rejected" }`)
- **Job Seeker (`/api/jobseeker`, seeker session required)**
  - `GET /jobs`, `POST /apply/:id`, `GET /applied-jobs`

## Deployment Notes

- **Frontend (Vercel):** `client/vercel.json` rewrites routes to `/index.html` for React Router. Set `VITE_API_URL` to your deployed backend URL.
- **Backend (Render / Node host):** `server/server.js` sets `trust proxy` to `1` and switches session cookies to `secure: true` and `sameSite: "none"` when `NODE_ENV=production`. Set `CLIENT_URL` to your deployed frontend origin so CORS and cookies work across domains.

## License

This project is licensed under the [MIT License](./LICENSE).
