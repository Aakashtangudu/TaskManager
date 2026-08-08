# Task Manager API

A full-stack Task Manager built with **Node.js**, **Express**, and **MongoDB** (NoSQL). Supports full CRUD operations (Create, Read, Update, Delete) through a REST API, with a clean vanilla JS frontend for managing tasks in the browser.

**RISE, WORK, REPEAT.**

---

## Features

- Create tasks with a title, optional description, and due date
- Track task status: **Pending → In Progress → Done**
- Filter tasks by status (Active / Pending / In Progress / Done)
- Update status via dropdown, delete tasks instantly
- Data persists in MongoDB Atlas (cloud-hosted NoSQL database)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Database | MongoDB Atlas |
| ODM | Mongoose |
| Backend | Node.js, Express |
| Frontend | HTML, CSS, JavaScript (vanilla, no framework) |
| Testing | Postman |

---

## Project Structure

```
task-manager-api/
├── models/
│   └── Task.js          # Mongoose schema for a task
├── routes/
│   └── tasks.js          # CRUD API routes
├── public/
│   └── index.html         # Frontend (HTML + CSS + JS)
├── server.js               # Express app entry point
├── package.json
└── .gitignore
```

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/tasks` | Create a new task |
| `GET` | `/api/tasks` | Get all tasks |
| `GET` | `/api/tasks/:id` | Get a single task by ID |
| `PUT` | `/api/tasks/:id` | Update a task |
| `DELETE` | `/api/tasks/:id` | Delete a task |

**Example request body (POST/PUT):**
```json
{
  "title": "Learn MongoDB",
  "description": "Finish the NoSQL project",
  "status": "pending",
  "dueDate": "2026-08-15"
}
```

---

## Getting Started (Run Locally)

### Prerequisites
- [Node.js](https://nodejs.org/) installed
- A free [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register) cluster

### 1. Clone the repo
```bash
git clone https://github.com/Aakashtangudu/TaskManager.git
cd TaskManager
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure environment variables
Create a `.env` file in the root folder:
```
MONGODB_URI=your_mongodb_atlas_connection_string
PORT=5000
```

### 4. Run the server
```bash
npm run dev
```

### 5. Open the app
Visit **http://localhost:5000** in your browser.

---

## Testing the API

All endpoints were tested with [Postman](https://www.postman.com/downloads/) before the frontend was built, to verify the backend and database connection independently.

---

## Notes

- `.env` is excluded via `.gitignore` — you must create your own with your own MongoDB connection string to run this project.
- This project uses MongoDB Atlas (cloud) rather than a local MongoDB installation, so no local database setup is required.
