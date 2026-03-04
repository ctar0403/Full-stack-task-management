# Task Manager Web App

A full-stack task management application built with Django REST Framework and React.

## Features

- View all tasks
- Create new tasks
- Update existing tasks
- Mark tasks as completed
- Delete tasks

## Tech Stack

**Backend:** Django 4.2.7, Django REST Framework 3.14.0, SQLite  
**Frontend:** React 18.2.0, Axios

## Project Structure

```
/backend/    → Django project
/frontend/   → React project
```

## Setup Instructions

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Create virtual environment:
```bash
python -m venv venv
```

3. Activate virtual environment:
- Windows: `venv\Scripts\activate`
- Mac/Linux: `source venv/bin/activate`

4. Install dependencies:
```bash
pip install -r requirements.txt
```

5. Run migrations:
```bash
python manage.py makemigrations
python manage.py migrate
```

6. Create superuser (optional):
```bash
python manage.py createsuperuser
```

7. Start development server:
```bash
python manage.py runserver
```

Backend will run on `http://localhost:8000`

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start development server:
```bash
npm start
```

Frontend will run on `http://localhost:3000`

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/tasks/` | List all tasks |
| POST | `/tasks/` | Create a new task |
| GET | `/tasks/{id}/` | Retrieve a task by ID |
| PUT | `/tasks/{id}/` | Update a task (title & description) |
| PATCH | `/tasks/{id}/` | Toggle task completed status |
| DELETE | `/tasks/{id}/` | Delete a task |

## API Request Examples

**Create Task:**
```json
POST /tasks/
{
  "title": "Complete project",
  "description": "Finish the task manager app"
}
```

**Update Task:**
```json
PUT /tasks/1/
{
  "title": "Updated title",
  "description": "Updated description"
}
```

**Toggle Completed:**
```json
PATCH /tasks/1/
{
  "completed": true
}
```

## Notes

- Backend uses `viewsets.ViewSet` (not ModelViewSet) as required
- CORS is enabled for local development
- SQLite database is used for simplicity
- Frontend handles loading states and error messages
