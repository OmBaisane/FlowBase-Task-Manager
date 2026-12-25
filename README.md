# FlowBase — Real-Time Task Manager

<p align="center">
  <strong>CONNECT. COLLABORATE. TRACK.</strong>
</p>

<p align="center">
  A real-time full-stack task management application with role-based access control and live task synchronization.
</p>

<p align="center">
  <a href="https://github.com/OmBaisane/FlowBase-Task-Manager">GitHub Repository</a>
</p>

---

## Overview

FlowBase is a real-time full-stack task management application built with Angular, Node.js, Express, MongoDB, and Socket.IO.

It provides separate experiences for administrators and users, allowing teams to manage task assignments, monitor progress, and synchronize task updates in real time.

The application combines a structured Angular frontend with a REST API backend, JWT authentication, role-based authorization, and real-time communication.

## ✨ Features

### Admin Dashboard
- Manage users.
- Assign tasks to users.
- Monitor task progress.
- View dashboard overview.

### User Dashboard
- View assigned tasks.
- Update task status.
- Receive real-time task synchronization.

### Authentication & Authorization
- JWT authentication.
- Role-based access control.
- Protected application functionality.
- Password hashing using bcryptjs.

### Real-Time Communication
- Live task synchronization using Socket.IO.
- Real-time updates between connected clients.

### User Experience
- Dark and light mode.
- Responsive interface.
- Form validation.
- Error handling.

### Backend & API
- REST API architecture.
- MongoDB and Mongoose integration.
- Authentication and authorization middleware.

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend Framework | Angular |
| Frontend Language | TypeScript |
| Styling | Tailwind CSS |
| Data Visualization | Chart.js |
| Backend Runtime | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB, Mongoose |
| Real-Time Communication | Socket.IO |
| Authentication | JWT |
| Password Hashing | bcryptjs |

## 📁 Project Structure

```text
FlowBase-Task-Manager/
├── backend/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── server.js
│
└── frontend/
    └── src/
        ├── app/
        │   ├── components/
        │   ├── pages/
        │   ├── services/
        │   └── guards/
        ├── assets/
        ├── environments/
        └── index.html
```

## 🚀 Getting Started

### Prerequisites

Before running the project locally, make sure you have:

- Node.js
- npm
- Angular CLI
- MongoDB (local installation or Atlas account)
- Git

Install Angular CLI if it is not already installed:

```bash
npm install -g @angular/cli
```

### 1. Clone the Repository

```bash
git clone https://github.com/OmBaisane/FlowBase-Task-Manager.git
```

### 2. Navigate into the Project

```bash
cd FlowBase-Task-Manager
```

### 3. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Install backend dependencies:

```bash
npm install
```

### 4. Configure Backend Environment Variables

Create a `.env` file inside the `backend/` directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Replace the placeholder values with your actual credentials.

**Security Notes:**
- Never commit `.env` files or real credentials.
- Use a strong, unique JWT secret.
- Keep database credentials and authentication secrets server-side.

### 5. Start the Backend

```bash
npm run dev
```

### 6. Frontend Setup

Open a separate terminal and navigate to the frontend directory:

```bash
cd FlowBase-Task-Manager/frontend
```

Install frontend dependencies:

```bash
npm install
```

### 7. Start the Angular Development Server

```bash
ng serve
```

Open the local frontend URL shown in your terminal.

## ⚙️ Available Scripts

### Backend

| Command | Description |
|---|---|
| `npm run dev` | Start the backend development server |

### Frontend

| Command | Description |
|---|---|
| `ng serve` | Start the Angular development server |

Other scripts should be documented only after checking the respective backend and frontend `package.json` files.

## 🏗️ Application Architecture

FlowBase separates its frontend, backend, database, and real-time communication responsibilities.

- **Angular:** Provides the user interface, application pages, services, and route guards.
- **Express.js:** Handles REST API requests and backend application logic.
- **MongoDB:** Stores application data.
- **Mongoose:** Provides database models and interaction.
- **JWT:** Supports authentication.
- **Socket.IO:** Enables real-time communication between connected clients.

## 📚 Key Learnings

Working on FlowBase provided practical experience with:

- Angular application architecture.
- TypeScript-based frontend development.
- Real-time communication using Socket.IO.
- JWT authentication and protected routes.
- Role-based authorization.
- REST API development using Node.js and Express.
- MongoDB and Mongoose integration.
- Frontend-backend communication.
- Team-based workflow management.

## 🔮 Future Improvements

Potential enhancements for future versions include:

- Notifications.
- File attachments.
- Activity logs.
- Team workspaces.
- Calendar integration.
- Email notifications.

These are potential improvements and are not part of the currently documented feature set.

## 📫 Contact

- **Portfolio:** https://portfolio-nine-phi-ry8fa70ws1.vercel.app
- **GitHub:** https://github.com/OmBaisane
- **LinkedIn:** https://www.linkedin.com/in/om-baisane
- **Email:** ombaisane29@gmail.com

## 📜 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

A full-stack project exploring real-time systems, authentication, and collaborative task management.
