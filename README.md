# 🎯 Event Management System  
*A DBMS Mini Project built using Django Framework & PostgreSQL*

---

## 📘 Overview

The **Event Management System** is a web application designed to streamline the planning and organization of events.  
The system provides separate modules for **Admin** and **Users**, allowing secure event scheduling, registration, and management.

This project is developed as part of a **Database Management System (DBMS)** academic requirement.

---

## 🚀 Key Features

### 👨‍💼 Admin
- Create, edit, update & delete events
- Manage registered users and bookings
- Dashboard with event statistics

### 👤 Users
- User signup & secure login
- Browse and register for available events
- View booking history

---

## 🛠️ Tech Stack

| Component | Technology |
|----------|------------|
| Frontend | HTML, CSS, Bootstrap |
| Backend | Django Framework (Python) |
| Database | PostgreSQL / MySQL |
| Version Control | Git & GitHub |

---

## 🧱 System Modules

- **Authentication Module** (Admin/User Login)
- **Event Management Module**
- **Event Booking Module**
- **User Profile Management**
- **Database CRUD Operations**

---

## ⚙️ Installation & Setup

### Prerequisites
- Python 3.x
- Django Installed
- PostgreSQL / MySQL installed
- Git Installed

### Setup Steps

```bash
# 1️⃣ Clone this repository
git clone https://github.com/azeemshereef007/event-management-system.git
cd event-management-system

# 2️⃣ Create virtual environment
python -m venv venv
venv\Scripts\activate  # On Windows

# 3️⃣ Install required dependencies
pip install -r requirements.txt

# 4️⃣ Update database settings in settings.py

# 5️⃣ Apply migrations
python manage.py makemigrations
python manage.py migrate

# 6️⃣ Create admin account
python manage.py createsuperuser

# 7️⃣ Run server
python manage.py runserver
