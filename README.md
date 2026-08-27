# Full-Stack Task Management System

A production-ready full-stack task management application featuring secure JWT token-based authentication, unified client-server state synchronization, and complete RESTful CRUD operations. Built using Node.js, Express, MongoDB, and React (Vite).

## 📁 Repository Architecture

```text
fullstack-task-app/
├── backend/
│   ├── src/
│   │   ├── controllers/    # Route controllers (authController.js)
│   │   ├── middleware/     # JWT verification middleware (authMiddleware.js)
│   │   ├── models/         # Database schemas (User.js, Task.js)
│   │   ├── routes/         # Express routes (authRoutes.js, taskRoutes.js)
│   │   └── server.js       # Entry point & MongoDB connection setup
│   ├── .env
│   └── package.json
└── frontend/
    ├── src/
    │   ├── api/            # Axios instance with Authorization Bearer header interceptor
    │   ├── components/     # Reusable UI components (TaskForm.jsx)
    │   ├── context/        # Global Auth Context & session management
    │   ├── pages/          # View screens (Login.jsx, Register.jsx, Dashboard.jsx)
    │   ├── App.jsx         # Client-side router & route protection
    │   └── main.jsx        # App entry point
    ├── index.html
    └── package.json