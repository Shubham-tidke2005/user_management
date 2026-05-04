# 🚀 PHP User Management System (CRUD)

A simple and responsive **User Management System** built using **PHP, MySQL, HTML, and CSS**.
This project demonstrates basic **CRUD operations (Create, Read, Update, Delete)** with a modern UI.

---

## 📌 Features

* ✅ User Registration (Add User)
* 📋 Display Users in Table
* ✏️ Edit User Details
* ❌ Delete User
* 🕒 Auto Timestamp (`created_at`)
* 🎨 Responsive UI with animations and hover effects
* 🔙 Navigation (Back button support)

---

## 🛠️ Tech Stack

* **Frontend:** HTML, CSS
* **Backend:** PHP (Core PHP)
* **Database:** MySQL
* **Server:** XAMPP / Apache

---

## 📂 Project Structure

```
project-folder/
│
├── index.php          # Registration Form
├── users.php          # Display all users
├── edit_user.php      # Edit user details
├── config/
│   └── database.php   # Database connection
└── assets/ (optional)
    └── styles.css     # External CSS (if used)
```

---

## ⚙️ Database Setup

### 1. Create Database

```sql
CREATE DATABASE user_db;
```

### 2. Create Table

```sql
CREATE TABLE users_register (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50),
    password VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## ▶️ How to Run the Project

1. Install **XAMPP** or any local server

2. Start:

   * Apache
   * MySQL

3. Copy project folder to:

```
htdocs/
```

4. Open browser:

```
http://localhost/your-project-folder/
```

---

## 🔄 Workflow

1. Register user → `index.php`
2. Redirect to → `users.php`
3. Edit user → `edit_user.php?id=...`
4. Update data → saved in database

---

## 🔐 Security Improvements (Recommended)

* Use **prepared statements** to prevent SQL Injection
* Store passwords using:

```php
password_hash($password, PASSWORD_DEFAULT);
```

* Validate all user inputs

---

## 🎨 UI Highlights

* Gradient background design
* Smooth animations (fade-in)
* Responsive layout (mobile friendly)
* Hover effects on buttons and table rows

---

## 🚀 Future Improvements

* 🔐 Login & Authentication system
* 📦 Pagination for large data
* 🔍 Search & filter users
* 🌐 REST API integration
* 🎯 MVC structure

---

## 👨‍💻 Author


---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!

---
