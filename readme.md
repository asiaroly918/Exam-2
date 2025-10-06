# Task Manager Database

This repository contains the SQL code for creating and managing a **Task Manager** database. The database is designed to store and manage users and their tasks, with various operations to interact with the data.

---

## 📂 Database: `task_manager`

The **task_manager** database is built to handle task management for users. It follows a 1:N relationship between users and tasks.

---

## 📋 Table Structure

### 🧑 Users Table

Stores registered users.

| Column       | Type         | Description                          |
|--------------|--------------|--------------------------------------|
| `id`         | INT          | Primary key, auto-incremented        |
| `name`       | VARCHAR(100) | Full name of the user                |
| `email`      | VARCHAR(100) | Unique email address                 |
| `created_at` | TIMESTAMP    | When the user account was created    |

#### Sample Users:

- **Jordan Blake** – `jordan.blake@example.com`
- **Sofia Lim** – `sofia.lim@example.com`
- **Arjun Patel** – `arjun.patel@example.com`

---

### ✅ Tasks Table

Stores tasks assigned to users.

| Column       | Type          | Description                                          |
|--------------|---------------|------------------------------------------------------|
| `id`         | INT           | Primary key, auto-incremented                        |
| `user_id`    | INT           | Foreign key linked to `users.id`                    |
| `title`      | VARCHAR(255)  | Title of the task                                    |
| `description`| TEXT          | Description/details of the task                      |
| `status`     | ENUM          | Task status: Pending, In Progress, Completed, Cancelled |
| `created_at` | TIMESTAMP     | When the task was created                            |

#### Sample Tasks:

- "Database Optimization" assigned to **Jordan Blake**
- "Fix Login Bug" assigned to **Sofia Lim**
- "UX Testing" assigned to **Arjun Patel**

---

## 🔗 Relationships

A **1:N relationship** exists between `users` and `tasks`. Each user can have multiple tasks, but each task is assigned to only one user.

### Foreign Key:
```sql
ALTER TABLE `tasks`
  ADD CONSTRAINT `tasks_ibfk_1`
  FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE CASCADE;

