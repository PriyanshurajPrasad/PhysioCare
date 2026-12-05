# 🏥 PhysioCare – Physiotherapy Clinic Management Platform

<p align="center">
  <img src="https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?auto=format&fit=crop&w=1600&q=85" alt="PhysioCare Banner" width="100%" />
</p>

<p align="center">
  <strong>A Modern Full-Stack Physiotherapy Clinic Management System</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-API-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js" />
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/JWT-Authentication-black?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT" />
</p>

<p align="center">
  PhysioCare is a full-stack web application designed to simplify physiotherapy clinic operations through online appointment booking, patient management, service administration, testimonials, and an administrative dashboard.
</p>

---

## 🌟 Key Features

### 🔐 1. Authentication & Authorization
- User registration and login.
- JWT-based authentication.
- Role-based access control (User/Admin).
- Password hashing using bcrypt.
- Protected routes and authorized access.
- Secure user session management.

### 👤 2. User Management
- User profile management.
- Update personal information.
- Password change functionality.
- Personalized user experience.

### 📅 3. Appointment Management
- Online appointment booking.
- Create and manage appointments.
- Appointment status tracking.
- Status options: Pending, Approved, Completed, and Cancelled.
- Admin approval workflow.
- Appointment management for clinic administrators.

### 🏥 4. Service Management
- Create, read, update, and delete clinic services.
- Manage active and inactive services.
- Search and filter available services.
- Centralized service administration.

### ⭐ 5. Testimonial Management
- Patients can submit reviews and ratings.
- Admin approval workflow.
- Manage and moderate testimonials.
- Rating statistics.

### 📩 6. Contact Management
- Contact form submissions.
- Store and manage customer messages.
- Message status tracking.
- Admin response workflow.

### 📊 7. Admin Dashboard
- Centralized administrative dashboard.
- User management.
- Appointment management.
- Service management.
- Testimonial moderation.
- Contact message management.
- Overall clinic statistics.

---

## 🛠️ Tech Stack

### Frontend

| Technology | Purpose |
|---|---|
| React | UI development |
| Vite | Frontend build tool |
| Tailwind CSS | Styling |
| Axios | API communication |
| React Components | Reusable UI architecture |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | Database modeling |
| JWT | Authentication |
| bcrypt | Password hashing |
| express-validator | Input validation |
| CORS | Cross-origin resource sharing |

### Deployment
- Vercel
- MongoDB Atlas

---

## 🏗️ System Architecture

PhysioCare follows a client-server architecture with a React frontend, Express.js backend, and MongoDB database.

```text
                  USER / ADMIN
                       |
                       |
                  React Frontend
                       |
                       |
                   Axios API
                       |
                       |
                Node.js + Express
                       |
             +---------+---------+
             |         |         |
             |         |         |
        Auth System  Controllers  Middleware
             |         |         |
             +---------+---------+
                       |
                       |
                   Mongoose
                       |
                       |
                    MongoDB
                       |
                       |
                Application Data
                       |
             +---------+---------+
             |         |         |
         Users    Appointments  Services
             |         |         |
        Testimonials  Contacts  Statistics
```

### Application Workflow

1. Users register or log in to the application.
2. JWT authentication verifies user identity.
3. Role-based authorization controls access to protected features.
4. Users browse physiotherapy services and book appointments.
5. Appointment information is stored in MongoDB.
6. Administrators manage users, appointments, services, and testimonials.
7. The dashboard displays clinic-related statistics and operational information.

---

## 📂 Project Structure

```text
PhysioCare/
│
├── backend/
│   ├── config/
│   │   └── db.js
│   │
│   ├── models/
│   │   ├── User.js
│   │   ├── Appointment.js
│   │   ├── Service.js
│   │   ├── Testimonial.js
│   │   └── Contact.js
│   │
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── userController.js
│   │   ├── adminController.js
│   │   └── publicController.js
│   │
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── userRoutes.js
│   │   ├── adminRoutes.js
│   │   └── publicRoutes.js
│   │
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   ├── roleMiddleware.js
│   │   └── errorMiddleware.js
│   │
│   ├── utils/
│   │   └── generateToken.js
│   │
│   ├── app.js
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── layouts/
│   │   ├── context/
│   │   ├── services/
│   │   └── assets/
│   │
│   ├── public/
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have installed:

- Node.js 16 or higher
- npm or Yarn
- MongoDB (local instance or MongoDB Atlas)

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd PhysioCare
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

For production:

```bash
npm start
```

The backend API runs on:

```text
http://localhost:5000
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the Vite development server:

```bash
npm run dev
```

Open the application in your browser using the local URL displayed by Vite, typically:

```text
http://localhost:5173
```

---

## 🔗 API Endpoints Overview

The backend provides REST APIs for authentication, user management, appointments, services, testimonials, and contact management.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate user |

### User Management

| Module | Description |
|---|---|
| Profile | Fetch and update user profile |
| Password | Change account password |

### Appointment Management

- Create appointments.
- View appointment details.
- Manage appointment status.
- Approve or cancel appointments.
- Track appointment history.

### Service Management

- Create clinic services.
- Retrieve available services.
- Update service details.
- Delete services.
- Search and filter services.

### Testimonial Management

- Submit patient reviews.
- Approve or manage testimonials.
- Retrieve ratings and statistics.

### Contact Management

- Submit contact messages.
- Retrieve contact submissions.
- Track message status.
- Manage administrative responses.

### Utility Routes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | API health check |
| GET | `/api` | API information |

---

## 🔒 Security Features

- JWT-based authentication.
- Password hashing with bcrypt.
- Role-based authorization.
- Protected API routes.
- Input validation.
- CORS configuration.
- Centralized error handling.

---

## ☁️ Deployment

PhysioCare supports deployment using:

### Frontend
- Vercel

### Backend
- Vercel

### Database
- MongoDB Atlas

The frontend and backend are deployed as separate application services, with MongoDB Atlas providing persistent database storage.

---

## 🎯 Use Cases

- **Patients:** Book appointments and explore physiotherapy services.
- **Clinic Administrators:** Manage appointments and patient-related operations.
- **Physiotherapists:** Organize clinic services and appointment schedules.
- **Clinic Management:** Monitor testimonials, contact submissions, and operational statistics.

---

## 💡 Project Highlights

- Full-stack MERN application.
- Separate User and Admin roles.
- JWT authentication and RBAC.
- Appointment booking and approval workflow.
- Dynamic clinic service management.
- Patient testimonial moderation.
- Centralized admin dashboard.
- RESTful API architecture.
- Responsive React frontend.

---

## 📜 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

<p align="center">
  <strong>PhysioCare – Making Physiotherapy Management Simpler and Smarter. 🏥</strong>
</p>
