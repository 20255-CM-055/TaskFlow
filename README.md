# TaskFlow – Full Stack Task Management Application

TaskFlow is a full-stack task management application built using React.js, Node.js, Express.js, and MongoDB. It allows users to register, authenticate, and efficiently manage their tasks through a simple and responsive interface.

## 🚀 Live Demo

- **Frontend:** [TaskFlow Application](https://task-flow-trq8.vercel.app/)
- **Backend:** [TaskFlow API](https://task-flow-black-phi.vercel.app/)

## ✨ Features

### Authentication & Security
- User registration and login
- Email OTP verification
- Forgot password and password reset
- Secure password hashing using bcryptjs
- JWT-based authentication
- Protected API routes

  ## 📧 Email Verification & OTP Authentication

TaskFlow uses email-based OTP verification to provide an additional layer of account security.

- Users must register with a valid email address that they can access.
- During registration, an OTP is sent to the registered email address for verification.
- Users must enter the received OTP to complete the email verification process.
- The registered email address is also used for the forgot password and password reset process.
- When users request a password reset, an OTP is sent to their registered email address.
- Users must enter the valid OTP to proceed with resetting their password.

**Note:** Please use an active email address that you have access to. You need to be able to receive and enter OTPs to complete email verification and password recovery.

### Task Management
- Create, view, update, and delete tasks
- Task status management
- Task priority management
- Due date management
- User-specific task listing

### User Experience
- Responsive user interface
- Loading states and error handling
- Simple and intuitive navigation

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, CSS |
| Routing | React Router |
| API Communication | Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| ODM | Mongoose |
| Authentication | JSON Web Tokens (JWT) |
| Password Security | bcryptjs |
| Email Service | Nodemailer |
| Deployment | Vercel |

## 🏗️ Application Architecture

TaskFlow follows a client-server architecture.

```text
             User
              |
              v
       React Frontend
              |
            Axios
              |
              v
       Express REST APIs
              |
       Authentication
         Middleware
              |
              v
        Mongoose ODM
              |
              v
         MongoDB Atlas
```

## 📁 Project Structure

```text
TaskFlow/
│
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── vercel.json
│   └── package.json
│
└── README.md
```

## 🔐 Authentication

TaskFlow implements JWT-based authentication and secure password handling.

1. Users register using their details.
2. Email OTP verification confirms their email address.
3. Passwords are hashed using bcryptjs before being stored in MongoDB.
4. During login, the entered password is compared with the stored password hash.
5. After successful authentication, the backend generates a JWT.
6. The frontend stores the authentication information and includes the JWT in the Authorization header for protected API requests.
7. Users can request an OTP to reset their forgotten passwords.

## 📋 Task Management

Each task contains the following information:

- Title
- Description
- Assigned user
- Status: Todo, In Progress, Completed
- Priority: Low, Medium, High
- Due date
- Created date

## 🔌 REST API Endpoints

The backend exposes REST APIs for authentication and task management.

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate a user |

Additional authentication functionality includes email OTP verification and password reset.

### Task Management APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tasks` | Retrieve all tasks belonging to the authenticated user |
| POST | `/api/tasks` | Create a new task |
| GET | `/api/tasks/:id` | Retrieve a specific task |
| PUT | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |

**Note:** Protected endpoints require a valid JWT in the Authorization header.

## ⚙️ Local Setup

### Prerequisites

- Node.js
- npm
- MongoDB Atlas account
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/20255-CM-055/TaskFlow.git
cd TaskFlow
```

### 2. Set Up the Backend

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory:

```env
PORT=5000
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
EMAIL_USER=your_email_address
EMAIL_PASS=your_email_app_password
```

Start the backend:

```bash
npm run dev
```

The backend runs locally at `http://localhost:5000`.

### 3. Set Up the Frontend

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the frontend directory:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

The frontend will be available at `http://localhost:5173`.

## ☁️ Deployment

TaskFlow is deployed using Vercel, with MongoDB Atlas serving as the cloud database.

| Component | Deployment |
|---|---|
| Frontend | Vercel – `frontend` root directory |
| Backend | Vercel – `backend` root directory |
| Database | MongoDB Atlas |

### Production Environment Variables

**Backend:**
- `MONGO_URL`
- `JWT_SECRET`
- `EMAIL_USER`
- `EMAIL_PASS`

**Frontend:**
- `VITE_API_URL=https://task-flow-black-phi.vercel.app/api`

Environment variables are configured through the respective Vercel project settings.

## 🔒 Security Notes

- Environment variables and credentials are excluded from Git.
- Passwords are stored as hashes using bcryptjs.
- Protected routes validate JWTs.
- Authentication and authorization are handled by backend middleware.
- Never commit `.env` files or expose database credentials in frontend code.

## 👩‍💻 Author

Developed as a full-stack application demonstrating frontend development, REST API design, database integration, authentication, and cloud deployment.
