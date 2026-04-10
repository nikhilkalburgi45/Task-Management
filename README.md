# Task Manager

A full stack Task Manager application built with React (Vite) + Node.js (Express) + MongoDB.

## Features

- Create, view, update, and delete tasks
- Mark tasks as completed / pending
- Edit task titles inline
- Filter tasks by All / Pending / Completed
- Loading and error states throughout
- Docker support for one-command setup

---

## Project Structure

```
task-manager/
├── backend/
│   ├── src/
│   │   ├── config/db.js         # MongoDB connection
│   │   ├── models/Task.js       # Mongoose schema
│   │   ├── controllers/         # Request handlers
│   │   └── routes/              # Express routes
│   ├── server.js
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── api/tasks.js         # All API calls
│   │   ├── components/          # TaskForm, TaskItem, TaskFilter
│   │   └── App.jsx
│   ├── vite.config.js
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## Option 1 — Run with Docker (recommended)

**Prerequisites:** Docker + Docker Compose installed.

```bash
docker-compose up --build
```

- Frontend → http://localhost:3000
- Backend  → http://localhost:5000
- MongoDB  → localhost:27017

---

## Option 2 — Run locally

**Prerequisites:** Node.js 18+, MongoDB running locally.

### Backend

```bash
cd backend
cp .env.example .env        # edit if needed
npm install
npm run dev                 # starts on http://localhost:5000
```

### Frontend

```bash
cd frontend
npm install
npm run dev                 # starts on http://localhost:3000
```

> The Vite dev server proxies `/tasks` requests to `localhost:5000` automatically.

---

## API Reference

| Method | Endpoint      | Body                          | Description          |
|--------|---------------|-------------------------------|----------------------|
| GET    | /tasks        | —                             | Get all tasks        |
| GET    | /tasks?status=pending\|completed | —          | Filter tasks         |
| POST   | /tasks        | `{ title: string }`           | Create a task        |
| PATCH  | /tasks/:id    | `{ title?, completed? }`      | Update a task        |
| DELETE | /tasks/:id    | —                             | Delete a task        |

---

## Assumptions & Trade-offs

- **In-memory vs DB:** Used MongoDB with Mongoose for proper persistence and realistic data modeling.
- **Auth:** No authentication — out of scope for this exercise.
- **Styling:** Minimal custom CSS, no UI library — keeps bundle small and avoids unnecessary dependencies.
- **Edit disabled on completed tasks:** A completed task's title is locked to prevent confusing UX; mark it pending first to edit.
- **Filter counts:** Counts reflect the current filtered list. For exact global counts a separate aggregation call would be needed — skipped to keep it simple.
