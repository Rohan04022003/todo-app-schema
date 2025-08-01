# ✅ Todo App – Mongoose Schema Modeling

This project is a part of my backend development learning series, focused on understanding how to design schema structures for a **task management (todo)** application using **MongoDB** and **Mongoose**.

---

## 📁 Schemas Included

### ✅ `User` Schema

- Fields: name, email, password
- Can be extended to support authentication and task ownership

### ✅ `Todo` Schema

- Fields: title, description, status, deadline
- References the `User` model to associate tasks with users
- Includes default status (`pending`) and enums for status control

### ✅ `SubTodo` Schema _(Modular/Optional)_

- Fields: subTaskTitle, parentTodoId, isCompleted
- Helps in breaking larger tasks into smaller, manageable subtasks
- Linked to `Todo` via `ObjectId`

---

## 🧠 Key Concepts Practiced

- Relational modeling using `Schema.Types.ObjectId`
- Enum values and default field settings
- Optional sub-document modeling using separate schema (`subTodo`)
- Basic modular schema design pattern

---

## 💡 What I Learned

- How to build a real-world task management backend structure
- Managing multiple levels of tasks (Todo → SubTodo)
- Validating and structuring user-assigned task data
- Creating a scalable and maintainable schema setup for productivity apps

---

## 🚀 Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- JavaScript

---

## 🧱 Folder Structure Example

models/
todos/
todo.models.js
sub_todo.models.js
user.models.js

yaml
Copy
Edit

---

## 🧑‍💻 Author

**Rohan Kumar Mahto**  
📧 rohankumar993985@gmail.com  
🌐 https://rohan-portfolio-eta.vercel.app  
🔗 https://www.linkedin.com/in/rohan-mahto-5521aa253/  
💻 https://github.com/Rohan04022003
