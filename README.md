# React Notes App
A simple React Notes application that allows users to add and delete notes.
Notes are persisted using browser LocalStorage and the app is fully
Dockerized using a multi-stage Docker build.

# Features
- Add and delete notes
- Persistent storage using LocalStorage
- Lightweight React UI
- Production-ready Docker container
- Served via Nginx

# Tech Stack
- React (Hooks)
- JavaScript
- Docker
- Nginx

# Run Locally (Without Docker)
```bash
npm install
npm start

**# Run with Docker**
docker build -t react-notes-app .
docker run -p 3000:80 react-notes-app
