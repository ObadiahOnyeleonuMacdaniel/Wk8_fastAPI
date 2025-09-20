# FastAPI CRUD API – Students & Courses

This project is a simple CRUD API built with **FastAPI**, **SQLite**, and **SQLAlchemy**.  
It allows you to manage **Students** and **Courses** with endpoints to create, read, update, and delete records.

---

## 🚀 Features
- **Students**: Create, Read, Update, Delete
- **Courses**: Create, Read, Update, Delete
- SQLite database (`students_courses.db`) for persistence
- Interactive API documentation via Swagger UI and ReDoc

---

## 📦 Installation & Setup

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd <your-repo-folder>

### 2. Create a Virtual Environment (Optional but Recommended)
python -m venv venv
# Activate it
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
source venv/bin/activate


### 3. Install Dependencies
pip install fastapi uvicorn sqlalchemy pydantic

### 4. Run the FastAPI Server
uvicorn main:app --reload

