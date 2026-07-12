# InkCraft- Django based Blogging System

A full-featured blogging platform built with **Django**, showcasing real-world backend development practices. This project includes authentication, role-based authorization, blog management, comments, dashboards, search, pagination, media uploads, and deployment-ready configuration.

## ✨ Features

### Authentication & User Management
- User registration and login/logout
- Role-based access control (Admin, Manager, Editor, Author)
- Django Groups and Permissions
- Protected routes using decorators and permission checks

### Blog Management
- Create, Read, Update, Delete (CRUD) operations for blog posts
- Category management
- Automatic unique slug generation
- Featured and recent posts
- Rich image upload support

### Comments
- Authenticated users can add comments
- Comment management system

### Dashboard
- Separate dashboards for Managers and Editors
- Statistics and content overview
- Permission-based navigation

### Search & Navigation
- Blog search functionality
- Pagination
- Search query persistence
- Category filtering

### Media & Static Files
- Image uploads
- Static and media file configuration
- Production-ready project structure

### Deployment
- Deployment-ready configuration
- Supports SQLite for development
- Compatible with PostgreSQL and MySQL for production

---

## 🛠 Tech Stack

- Python 3.10+
- Django 4.x / 5.x
- HTML5
- CSS3
- Bootstrap
- SQLite (Development)
- PostgreSQL / MySQL (Production)

---

## 📂 Project Structure

```
blog_project/
├── accounts/
├── blog/
├── category/
├── dashboard/
├── templates/
├── static/
├── media/
├── manage.py
└── requirements.txt
```

---

## 🚀 Getting Started

### Clone the repository

```bash
git clone https://github.com/your-username/django-blog.git
cd django-blog
```

### Create a virtual environment

```bash
python -m venv .venv
```

### Activate the virtual environment

**Windows**

```bash
.venv\Scripts\activate
```

**Linux/macOS**

```bash
source .venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Apply migrations

```bash
python manage.py migrate
```

### Create a superuser

```bash
python manage.py createsuperuser
```

### Run the development server

```bash
python manage.py runserver
```

Visit:

```
http://127.0.0.1:8000/
```

---

## 📚 Concepts Covered

- Django Models
- Django ORM
- Views & URL Routing
- Template Inheritance
- Forms & ModelForms
- Authentication
- Authorization
- Django Admin Customization
- File Uploads
- Pagination
- Search
- Slugs
- Media & Static Files
- Deployment Best Practices

---

## 📸 Screenshots

Add screenshots of your application here.

---

## 📄 License

This project is for educational and learning purposes.

---

## 👨‍💻 Author

Developed as a Django backend project for learning and demonstrating real-world Django development.
