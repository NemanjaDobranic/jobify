# Jobify

A job application tracker built on the **MERN stack**. Register, log every job you apply for, and keep its status up to date as it moves from pending to interview or declined.

## Features

- **Accounts.** Register and log in. Passwords are hashed with bcrypt and sessions use JSON Web Tokens.
- **Protected dashboard.** The dashboard routes are only reachable when logged in.
- **Add and edit jobs.** Position, company, location, job type (full-time, part-time, remote, internship) and status (pending, interview, declined).
- **All jobs.** A card list of your applications with edit and delete actions. Each user sees only their own jobs.
- **Profile.** Update your name, email and location.
- **Error handling.** Custom API error classes and a central error-handling middleware return consistent messages, shown in the UI as alerts.

The stats page and its endpoint are placeholders and not implemented yet.

## Screenshots

### Landing page

![Landing page](./screenshots/landing.png)

### Login and register

![Login and register](./screenshots/login.png)

### All jobs

![All jobs](./screenshots/all-jobs.png)

### Add job

![Add job](./screenshots/add-job.png)

### Profile

![Profile](./screenshots/profile.png)

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React, React Router, styled-components, Axios |
| State | React Context with `useReducer` |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose |
| Auth | JWT, bcryptjs |

## API

All routes are under `/api/v1`. Job routes require a valid token.

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/auth/register` | Create an account |
| `POST` | `/auth/login` | Log in |
| `PATCH` | `/auth/updateUser` | Update the profile |
| `GET` | `/jobs` | List your jobs |
| `POST` | `/jobs` | Create a job |
| `PATCH` | `/jobs/:id` | Update a job |
| `DELETE` | `/jobs/:id` | Delete a job |

## Project structure

```
server.js       Express app
routes/         auth and jobs routes
controllers/    request handlers
models/         User and Job schemas
middleware/     authentication, error handler, not found
errors/         custom API errors
db/             MongoDB connection
client/         React app
└── src/
    ├── pages/        Landing, Register, dashboard (AddJob, AllJobs, Profile, Stats)
    ├── components/   navbar, sidebars, form rows, job cards
    └── context/      global state, actions and reducer
```

## Getting started

Requirements: Node.js and a MongoDB database.

```bash
git clone https://github.com/NemanjaDobranic/jobify.git
cd jobify
npm install
npm install --prefix client
```

Create a `.env` file in the repository root:

```
MONGO_URL=your-mongodb-connection-string
JWT_SECRET=a-long-random-secret
JWT_LIFETIME=1d
PORT=5000
```

Start the server and the client together:

```bash
npm start
```

The API runs on `http://localhost:5000` and the app on `http://localhost:3000`.
