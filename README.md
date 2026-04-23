# 🚀 CRUD React + Django App

A full-stack CRUD application built using React for the frontend and Django for the backend. The project demonstrates a clean separation of concerns with API-driven communication, containerized setup using Docker, and CI workflow integration.

---

# ✨ Features

- Create, Read, Update, Delete (CRUD) operations  
- RESTful API built with Django  
- React-based frontend UI  
- API integration between frontend and backend  
- Dockerized environment for consistent setup  
- CI workflow for automated testing  

---

# 🧠 Tech Stack

## Frontend
- React  
- JavaScript  

## Backend
- Django  
- Django REST Framework  

## Database
- SQLite (default) / configurable  

## DevOps
- Docker  
- Docker Compose  
- CI (GitHub Actions)

---

# 🏗️ Architecture Overview

The application follows a client-server architecture:

- React frontend handles UI and user interaction  
- Django backend exposes REST APIs  
- Frontend communicates with backend via HTTP requests  

Flow:
Client (React) → API (Django) → Database

---

# 📁 Project Structure

```bash
frontend/        → React application  
backend/         → Django backend  
.github/workflows → CI configuration  
docker-compose.yml → Multi-container setup  
.env.example     → Environment variables template  
```

---

# ⚙️ Getting Started

## 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
```

---

## 2. Setup environment variables
```bash
cp .env.example .env
```

Update values as needed.

---

## 3. Run with Docker (Recommended)

```bash
docker-compose up --build
```

- Frontend: http://localhost:3000  
- Backend API: http://localhost:8000  

---

## 4. Run without Docker

### Backend
```bash
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

### Frontend
```bash
cd frontend
npm install
npm start
```

---

# 🔌 API Overview

Typical endpoints:

- `GET /api/items/` → list items  
- `POST /api/items/` → create item  
- `PUT /api/items/:id/` → update item  
- `DELETE /api/items/:id/` → delete item  

---

# 🔄 CI/CD

- GitHub Actions workflow configured in `.github/workflows`  
- Runs automated checks/tests on push  

---

# 🚧 Future Improvements

- Add authentication (JWT)  
- Switch to PostgreSQL for production  
- Add caching (Redis)  
- Improve UI/UX  
- Deploy to cloud (AWS / DigitalOcean)

---

# 📄 License

This project is licensed under the MIT License.
