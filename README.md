# SDS ERP

SDS ERP is a comprehensive **Enterprise Resource Planning (ERP)** backend built with **Flask (Python)**.  
It provides RESTful APIs for managing users, departments, attendance, leaves, permissions, tasks, and more.  
This API is designed to support a frontend ERP application.

---

## 🚀 Features

- User Authentication (JWT)
- User Management (CRUD)
- Department & Designation Management
- Attendance Records
- Leave & Permission Requests
- Task Management
- Role & Access Control
- Modular API Structure

---

## 🛠️ Tech Stack

- Python 3.x  
- Flask  
- Flask-SQLAlchemy  
- Flask-Migrate  
- Flask-JWT-Extended  
- MySQL / SQLite  
- REST API Architecture  

---

## 📁 Project Structure

```
sds-erp/
│
├── app/
│   ├── auth/
│   ├── users/
│   ├── departments/
│   ├── attendance/
│   ├── leaves/
│   ├── permissions/
│   ├── tasks/
│   └── __init__.py
│
├── migrations/
├── config.py
├── run.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```
git clone https://github.com/mahalakshmi0606/sds-erp.git
cd sds-erp
```

### 2. Create Virtual Environment

```
python -m venv venv
```

Activate virtual environment:

Windows:
```
venv\Scripts\activate
```

Mac/Linux:
```
source venv/bin/activate
```

### 3. Install Dependencies

```
pip install -r requirements.txt
```

---

## 🗄️ Database Configuration

Create a database (MySQL or SQLite) and update the database URL in `config.py`:

Example for MySQL:

```
SQLALCHEMY_DATABASE_URI = "mysql+pymysql://username:password@localhost/sds_erp_db"
```

Or SQLite:

```
SQLALCHEMY_DATABASE_URI = "sqlite:///sds_erp.db"
```

---

## 🔄 Database Migrations

```
flask db init
flask db migrate -m "Initial migration"
flask db upgrade
```

---

## ▶️ Run the Application

```
python run.py
```

The backend server will run at:

```
http://127.0.0.1:5000
```

---

## 📡 API Endpoints (Examples)

### Authentication
- `POST /api/auth/login` – Login user

### Users
- `GET /api/users`
- `POST /api/users`
- `PUT /api/users/<id>`
- `DELETE /api/users/<id>`

### Departments
- `GET /api/departments`
- `POST /api/departments`
- `PUT /api/departments/<id>`
- `DELETE /api/departments/<id>`

### Attendance
- `POST /api/attendance`
- `GET /api/attendance`

### Leaves & Permissions
- `POST /api/leaves`
- `POST /api/permissions`
- `GET /api/leaves`
- `GET /api/permissions`

### Tasks
- `GET /api/tasks`
- `POST /api/tasks`

---

## 🔐 Environment Variables (Optional)

```
FLASK_ENV=development
SECRET_KEY=your_secret_key
JWT_SECRET_KEY=your_jwt_secret
```

---

## 🤝 Contributing

1. Fork the repository  
2. Create a new branch  
3. Make changes  
4. Commit & push  
5. Create a Pull Request

---

## 👩‍💻 Author

**Mahalakshmi M**  
Full Stack Developer
