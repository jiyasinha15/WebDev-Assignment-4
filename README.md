# 🔐 Secure Connect – Secure Communication Platform

A secure, full-stack communication platform built using **Node.js, Express.js, MongoDB and Socket.IO**. Secure Connect provides user authentication, personal note management, real-time messaging and role-based access control through an interactive dashboard.

## 🚀 Features

### 1. User Authentication
- User registration and login.
- Password hashing using bcrypt.
- JWT-based authentication.
- Secure access to protected routes.

### 2. Notes Management (CRUD)
- Create personal notes.
- View saved notes.
- Update existing notes.
- Delete notes.
- Users can access their own notes.

### 3. Real-Time Communication
- Instant messaging using Socket.IO.
- Room-based communication.
- Previous message history.
- Real-time message delivery.

### 4. Role-Based Access Control (RBAC)
- Separate user and admin roles.
- Protected admin routes.
- Unauthorized access prevention.
- Admin-only user management.

### 5. Admin Dashboard
- View registered users.
- Display usernames, email addresses and roles.
- View total registered accounts.
- Passwords are excluded from the user listing.

### 6. Event-Driven Architecture
- EventEmitter implementation.
- User registration events.
- User login events.

### 7. Modern User Interface
- Dark and Purple theme.
- Responsive dashboard.
- Interactive navigation.
- Clean and user-friendly interface.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Frontend structure |
| CSS3 | Styling and responsive UI |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| MongoDB Native Driver | Database connectivity |
| Socket.IO | Real-time communication |
| JWT | Authentication |
| bcrypt | Password hashing |
| EventEmitter | Event-driven programming |

## 📁 Project Structure

```text
secure-connect/
│
├── config/
│   └── db.js
│
├── models/
│   ├── User.js
│   ├── Note.js
│   └── Message.js
│
├── middleware/
│   ├── auth.js
│   └── role.js
│
├── controllers/
│   ├── auth.controller.js
│   └── notes.controller.js
│
├── routes/
│   ├── auth.routes.js
│   └── notes.routes.js
│
├── sockets/
│   └── chat.js
│
├── events/
│   └── appEvents.js
│
├── public/
│   └── index.html
│
├── .env
├── .gitignore
├── package.json
└── server.js
```

## ⚙️ Installation and Setup

### Prerequisites

- Node.js
- MongoDB
- npm
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/jiyasinha15/WebDev-Assignment-4
```

### Step 2: Navigate to Project Directory

```bash
cd secure-connect
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure Environment Variables

Create a `.env` file in the root directory.

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017
DB_NAME=secure_connect
JWT_SECRET=your_secure_random_secret
```

**Important:** Never upload your actual `.env` file or JWT secret to GitHub.

### Step 5: Start MongoDB

Make sure your MongoDB server is running locally.

### Step 6: Run the Application

```bash
npm start
```

For development:

```bash
npm run dev
```

### Step 7: Open in Browser

```text
http://localhost:5000
```

## 🔗 API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup` | Register a new user |
| POST | `/api/auth/login` | Login existing user |

### Notes Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/notes` | Create a note |
| GET | `/api/notes` | Get user's notes |
| PUT | `/api/notes/:id` | Update a note |
| DELETE | `/api/notes/:id` | Delete a note |

### Admin Routes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/notes/admin-check` | Verify admin access |
| GET | `/api/notes/admin/users` | Retrieve registered users |

**Note:** Protected endpoints require a valid JWT token. Admin endpoints additionally require the administrator role.

## 🔐 Security Implementation

- Passwords are hashed using bcrypt before storage.
- JWT tokens authenticate users.
- Authentication middleware protects private routes.
- Role middleware restricts administrator-only operations.
- Users can access only their own notes.
- Password hashes are excluded from the admin user listing.
- Environment variables store sensitive configuration.

## 🧪 Testing

The following functionalities have been implemented and tested:

- User registration and login.
- JWT authentication.
- Notes creation and retrieval.
- Notes updating and deletion.
- Real-time messaging.
- Chat room functionality.
- EventEmitter login and registration events.
- Role-based authorization.
- Admin dashboard and registered users listing.

## 🎯 Project Objective

The main objective of Secure Connect is to develop a secure and interactive communication platform that combines authentication, personal information management and real-time messaging while maintaining controlled access through role-based authorization.

## 🔮 Future Enhancements

- Group chat and private messaging.
- Profile management.
- Password reset functionality.
- Enhanced admin management.
- Message notifications.
- Deployment with a cloud-hosted database.

## 👩‍💻 Author

**Jiya Sinha**

B.Tech – Computer Science and Engineering

GitHub: [github.com/jiyasinha15](https://github.com/jiyasinha15)

LinkedIn: [Jiya Sinha](https://linkedin.com/in/jiya-sinha-89b002387/)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Secure Connect – Private. Connected. Protected.**
