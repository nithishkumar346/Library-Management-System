# 📚 Library Management System (Python + SQLite)

A command-line Library Management System built with **Python** and **SQLite3** that allows Admins, Librarians, and Members to manage library operations such as adding books, borrowing, and returning them.

---

## 🚀 Features

### 👤 User Management
- Register new users with roles: **Admin**, **Librarian**, or **Member**
- Secure login with credentials
- Role-based menus and permissions

### 📗 Book Management
- Add new books to the library (Admin/Librarian only)
- Search books by **title** or **author**
- Track total and available copies

### 📘 Borrow & Return System
- Borrow books (only if available)
- Return borrowed books
- Automatically updates availability and record status

### 📊 Reports
- View all borrowed books for each user
- See borrow and return history with status updates

---

## 🗂️ Database Design

### **Tables**
1. **Users**
   | Column | Type | Description |
   |--------|------|-------------|
   | user_id | INTEGER | Primary Key |
   | name | TEXT | User’s full name |
   | email | TEXT | Unique email for login |
   | role | TEXT | Admin / Librarian / Member |
   | password | TEXT | User password (plain text by default) |

2. **Books**
   | Column | Type | Description |
   |--------|------|-------------|
   | book_id | INTEGER | Primary Key |
   | title | TEXT | Book title |
   | author | TEXT | Author name |
   | category | TEXT | Book category/genre |
   | total_copies | INTEGER | Total copies of the book |
   | available_copies | INTEGER | Copies currently available |

3. **Borrow_Records**
   | Column | Type | Description |
   |--------|------|-------------|
   | record_id | INTEGER | Primary Key |
   | user_id | INTEGER | References Users(user_id) |
   | book_id | INTEGER | References Books(book_id) |
   | borrow_date | TEXT | Date borrowed |
   | return_date | TEXT | Date returned |
   | status | TEXT | Borrowed / Returned |

---

## 🖥️ How to Run

### 1️⃣ Clone the repository
```bash
git clone https://github.com/<your-username>/Library-Management-System.git
cd Library-Management-System
