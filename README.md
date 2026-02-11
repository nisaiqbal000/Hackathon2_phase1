# 🚀 Hackathon II – Phase 1  
## Spec-Driven CLI Todo Application

---

## 📌 Overview

This project implements **Phase 1** of Hackathon II using a **Spec-Driven Development (SDD)** approach.

The application is a simple, modular, and reliable **command-line Todo App** built entirely using:

- 📜 Written Specifications  
- 🧠 Structured Planning  
- 🤖 Claude Code Router (CCR) for implementation  
- 🐍 Python (In-Memory Only)

No manual coding was done — all implementation strictly followed the defined specifications.

---

## 🎯 Phase 1 Objective

Build a CLI-based Todo application that:

- Stores tasks in memory  
- Supports full CRUD operations  
- Follows strict architectural rules  
- Separates business logic from CLI logic  
- Handles invalid input gracefully  

---

## 🏗️ Architecture

The application follows a **3-layer modular design**:

### 1️⃣ Data Layer
- `Task` model  

### 2️⃣ Business Logic Layer
- `TaskManager`  
- Handles CRUD operations  
- Manages in-memory task storage  

### 3️⃣ Presentation Layer
- CLI interface  
- User interaction loop  
- Menu-based navigation  

This ensures clean separation of concerns and maintainable code.

---

## 🧩 Features Implemented

✔ Add Task  
✔ View All Tasks  
✔ Update Task  
✔ Delete Task  
✔ Toggle Task Completion  
✔ Graceful Error Handling  
✔ Runtime In-Memory Storage  

---

## 📦 Project Structure

```
todo-app/
├── speckit.constitution
├── speckit.specify
├── speckit.plan
├── speckit.tasks
├── src/
│   ├── main.py
│   ├── todo.py
│   └── models.py
├── CLAUDE.md
└── README.md
```

---

## ⚙️ How to Run

### 1️⃣ Clone the repository

```bash
git clone https://github.com/yourusername/repository-name.git
cd repository-name
```

### 2️⃣ Run the application

```bash
python src/main.py
```

---

## 🧠 Spec-Driven Development Flow

Phase 1 was built using the following structured workflow:

1. Define Constitution (rules & constraints)  
2. Define Specification (WHAT to build)  
3. Define Plan (HOW to build)  
4. Define Tasks (Atomic breakdown)  
5. Implement using CCR  

This ensures traceability, clarity, and structured engineering.

---

## 🛑 Constraints (Phase 1)

- No database  
- No file storage  
- No web interface  
- No external frameworks  
- All data stored in memory  
- CLI only  

---

## ✅ Acceptance Criteria

- All 5 core features operational  
- Modular architecture  
- Clean separation of concerns  
- Graceful error handling  
- Fully functional via terminal  

---

## 👩‍💻 Author

Nisa Iqbal  
Hackathon II – Spec-Driven Development Project  

---

## ⭐ Why This Project Matters

This project demonstrates:

- Structured engineering discipline  
- Specification-first thinking  
- Clean architecture  
- AI-assisted development (CCR)  
- Professional Git workflow  

If you found this project useful, feel free to ⭐ the repository.
