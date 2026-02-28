# 🎓 University Management System (UMS)

A full-stack **Flask-based University Management System** that streamlines academic operations including student management, faculty control, attendance tracking, placements, events, and announcements.

🚀 **Live Demo:**
👉 https://huggingface.co/spaces/hishaaaam/UMS

---

## ✨ Features

### 👨‍🎓 Student Module

* Student dashboard
* Subject enrollment
* Assignment tracking
* Attendance monitoring
* Placement & event registration

### 👩‍🏫 Faculty Module

* Manage students
* Mark attendance
* Manage subjects
* Post assignments
* View analytics

### 🛠 Admin Panel

* User management
* Announcement system
* Placement drive management
* Event management
* Company records

### 📊 System Features

* Role-based authentication
* SQLite database
* Clean responsive UI
* Docker-ready deployment
* Hugging Face Spaces compatible

---

## 🧱 Tech Stack

* **Backend:** Flask (Python)
* **Frontend:** HTML, CSS, JavaScript
* **Database:** SQLite
* **Deployment:** Docker + Hugging Face Spaces
* **Server:** Gunicorn (supported)

---

## 📁 Project Structure

```
UMS/
├── app.py
├── requirements.txt
├── Dockerfile
├── README.md
├── update_db.py
├── database/
│   └── university.db
├── templates/
└── static/
```

---

## 🔐 Demo Credentials

Use these accounts to explore different roles:

### 👑 Admin

```
Username: admin
Password: admin123
```

### 👩‍🏫 Faculty

```
Username: faculty1
Password: pass123
```

### 👨‍🎓 Student

```
Username: 2024002
Password: pass123
```

✅ These credentials are pre-seeded in the database.

---

## 🚀 Run Locally

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/UMS.git
cd UMS
```

### 2️⃣ Create virtual environment

```bash
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
```

### 3️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Run the app

```bash
python app.py
```

Visit:

```
http://localhost:7860
```

---

## 🤗 Hugging Face Deployment

This project is configured for **Docker Spaces**.

### Required README header

```
---
title: University Management System
emoji: 🏫
colorFrom: purple
colorTo: blue
sdk: docker
app_file: app.py
pinned: false
---
```

### Deployment Steps

1. Create a new Space (SDK: Docker)
2. Upload project files
3. Wait for build
4. Open the Space URL

---

## ⚠️ Important Notes

* SQLite database is automatically copied to `/data` on Hugging Face for write access.
* Port is fixed to **7860** (HF requirement).
* Do not upload `.git` or local virtual environments.
* Persistent storage is handled by Hugging Face runtime.

---

## 🔮 Future Improvements

* Password hashing (bcrypt)
* PostgreSQL migration
* REST API layer
* Role-based middleware
* Advanced analytics dashboard
* JWT authentication
* Docker Compose for full production

---

## 👨‍💻 Author

**Hisham Hidayathulla**

* 💼 Computer Science Engineer
* 🤖 AI & Data Enthusiast
* 📊 Full-Stack Developer

---

## ⭐ Support

If you found this project helpful:

* ⭐ Star the repo
* 🍴 Fork it
* 🧠 Suggest improvements

---

**Built with Flask • Docker • Hugging Face Spaces**
