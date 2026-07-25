# 🏥 Hospital Management & Healthcare Platform

A full-stack healthcare management web application that connects **patients, doctors, and administrators** through a unified platform.

The system enables patients to discover doctors, view their available schedules, book appointments, manage medical records, and control access to those records. Doctors can manage their profiles and schedules, handle appointments, request access to patient records, and maintain consultation information.

The platform also includes **role-based authentication, doctor approval, notifications, reviews, consultation notes, and secure medical-record access**.

---

## 🌟 Overview

Managing healthcare involves much more than simply booking an appointment. Patients need a way to find doctors, check their availability, schedule consultations, maintain medical records, and share those records when necessary.

This project brings these workflows together into one application.

```text
                         HEALTHCARE PLATFORM
                                  │
              ┌───────────────────┼───────────────────┐
              │                   │                   │
              ▼                   ▼                   ▼
        Patient Services    Doctor Services      Administration
              │                   │                   │
        Find Doctors         Manage Profile       Doctor Approval
        View Slots           Set Schedule          Platform Control
        Book Appointment     Manage Appointments
        Medical Records      Request Records
        Reviews              Consultation Notes
              │                   │
              └─────────┬─────────┘
                        ▼
                  Notifications
```

---

# ✨ Key Features

## 👤 Patient Features

Patients can use the platform to:

* Register and securely log in
* Create and manage their patient profile
* Browse/search for doctors
* View doctor information
* Check doctor schedules
* View available appointment slots
* Book appointments based on doctor availability
* Manage appointments
* Upload medical records
* View and manage uploaded medical files
* Receive medical-record access requests from doctors
* Approve or reject access requests
* Revoke previously granted record access
* Receive application notifications
* Participate in consultation-related workflows
* Provide reviews/feedback

---

## 👨‍⚕️ Doctor Features

Doctors can use the platform to:

* Register and securely log in
* Create and manage their professional profile
* Maintain doctor-related information
* Manage their availability and schedules
* Provide appointment slots for patients
* View and manage appointments
* Access relevant patient information according to permissions
* Request access to specific patient medical records
* View approved patient records
* Add/manage consultation notes
* Receive notifications
* Participate in review and consultation workflows

---

## 🛡️ Admin Features

The application also contains administrative functionality for managing the healthcare platform.

Admin-related functionality includes:

* Administrative authentication/access
* Doctor verification and approval workflows
* Management of healthcare-related entities
* Platform-level administrative operations
* Authorized access required for administrative workflows

---

# 📅 Appointment Booking System

Appointment management is one of the major modules of the application.

Patients can select doctors and book appointments according to the doctors' available schedules.

### Appointment Flow

```text
Patient
   │
   ▼
Browse / Select Doctor
   │
   ▼
View Doctor Profile
   │
   ▼
View Doctor Schedule
   │
   ▼
Check Available Slots
   │
   ▼
Select Date & Time
   │
   ▼
Book Appointment
   │
   ▼
Appointment Stored
   │
   ▼
Doctor / Patient Manage Appointment
   │
   ▼
Consultation
```

This allows appointments to be organized around the doctor's configured availability rather than using unrestricted booking times.

---

# 🩺 Doctor Scheduling

Doctors can maintain their schedules so that patients can identify when they are available.

The scheduling system works together with the appointment module:

```text
Doctor
   │
   ▼
Defines Schedule
   │
   ▼
Available Slots
   │
   ▼
Patient Views Slots
   │
   ▼
Patient Selects Slot
   │
   ▼
Appointment Booked
```

This separates doctor availability from the actual appointment records.

---

# 📁 Medical Record Management

Patients can upload and manage medical documents through the platform.

Supported medical-record formats include common file types such as:

* PDF
* JPEG
* PNG

File uploads are processed by the backend using **Multer**.

Medical records remain associated with their respective patients and are subject to backend access-control checks.

---

# 🔐 Patient-Controlled Medical Record Access

Doctors may need previous medical reports while treating a patient. The application therefore provides a permission-based medical-record sharing mechanism.

Instead of automatically exposing patient records to doctors, the application allows doctors to request access to specific records.

### Record Access Flow

```text
Patient uploads medical record
             │
             ▼
       Record is stored
             │
             ▼
Doctor requests access to record
             │
             ▼
Patient receives access request
             │
       ┌─────┴─────┐
       │           │
       ▼           ▼
    Approve      Reject
       │           │
       ▼           ▼
Doctor gains     Access
permission       denied
       │
       ▼
Patient can revoke permission
```

The backend checks authorization before protected medical records are provided to a requester.

---

# 📝 Consultation Management

The platform includes consultation-related functionality that connects appointments with interactions between doctors and patients.

Consultation functionality includes support for:

* Doctor-patient consultations
* Consultation notes
* Appointment-related medical interactions
* Relevant patient information during healthcare workflows

This helps connect the appointment system with the medical-record functionality.

---

# ⭐ Reviews

The application includes a review system that supports feedback related to healthcare interactions.

This allows the platform to maintain review-related information alongside doctor and patient workflows.

---

# 🔔 Notification System

Notifications are used to keep users informed about important events in the application.

For example, notifications can be associated with:

* Medical-record access requests
* Approval/rejection of access requests
* Healthcare workflow updates
* Other user-related events

The backend also includes **Nodemailer** for email-related functionality.

---

# 🔑 Authentication & Authorization

## Authentication

The application uses **JWT (JSON Web Token)** based authentication.

A typical login flow is:

```text
User enters credentials
        │
        ▼
Backend receives login request
        │
        ▼
User retrieved from database
        │
        ▼
Password verified using bcrypt
        │
        ▼
JWT generated
        │
        ▼
Authenticated user accesses application
```

Passwords are handled using **bcrypt** instead of being stored directly as plain-text passwords.

---

## Authorization

Authentication answers:

> **Who is the user?**

Authorization answers:

> **What is that user allowed to do?**

Different users have different capabilities within the platform.

```text
                    Authenticated User
                           │
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            ▼
           Patient       Doctor        Admin
              │            │            │
        Patient Ops    Doctor Ops    Admin Ops
```

The backend performs authorization checks for protected operations such as medical-record access.

---

# 🏗️ System Architecture

The application follows a full-stack client-server architecture.

```text
┌────────────────────────────────────┐
│              FRONTEND              │
│                                    │
│       React + Tailwind CSS         │
│                                    │
│  User Interface & User Interaction │
└─────────────────┬──────────────────┘
                  │
                  │ HTTP / REST APIs
                  ▼
┌────────────────────────────────────┐
│              BACKEND               │
│                                    │
│       Node.js + Express.js         │
│                                    │
│ Authentication                    │
│ Business Logic                     │
│ Authorization                      │
│ File Handling                      │
└─────────────────┬──────────────────┘
                  │
                  │ SQL
                  ▼
┌────────────────────────────────────┐
│             DATABASE               │
│                                    │
│               MySQL                │
│                                    │
│ Users                              │
│ Profiles                           │
│ Appointments                       │
│ Medical Records                    │
│ Access Requests                    │
│ Notifications                      │
│ Reviews                            │
│ Consultation Data                  │
└────────────────────────────────────┘
```

---

# 🛠️ Tech Stack

## Frontend

* React
* JavaScript
* React Router
* Axios
* Tailwind CSS
* Vite

## Backend

* Node.js
* Express.js
* MySQL
* mysql2
* JSON Web Tokens (JWT)
* bcrypt
* Multer
* Nodemailer
* CORS
* dotenv

---

# 🔄 Application Workflow

A typical end-to-end healthcare interaction can look like:

```text
Patient Registration / Login
              │
              ▼
       Complete Profile
              │
              ▼
         Find Doctor
              │
              ▼
     View Doctor Details
              │
              ▼
     Check Available Slots
              │
              ▼
       Book Appointment
              │
              ▼
       Doctor Consultation
              │
              ▼
Doctor may require medical record
              │
              ▼
     Request Record Access
              │
              ▼
        Patient Approval
              │
              ▼
   Authorized Record Access
              │
              ▼
      Consultation Notes
              │
              ▼
        Review / Feedback
```

This workflow shows how the application's different modules work together rather than functioning as isolated features.

---

# 📁 Project Structure

```text
Hospital-Secure-File-Access-System/
│
├── backend/
│   │
│   ├── configs/
│   │   └── Application and database configuration
│   │
│   ├── controllers/
│   │   └── Application business logic
│   │
│   ├── middleware/
│   │   └── Authentication and request middleware
│   │
│   ├── migrations/
│   │   └── Database migrations
│   │
│   ├── models/
│   │   └── Database models and operations
│   │
│   ├── routes/
│   │   └── REST API routes
│   │
│   ├── scripts/
│   │   └── Setup and utility scripts
│   │
│   ├── uploads/
│   │   └── File upload handling
│   │
│   ├── utils/
│   │   └── Helper utilities
│   │
│   ├── index.js
│   └── package.json
│
├── frontend/
│   │
│   ├── src/
│   │   ├── React application source
│   │   └── UI components/pages
│   │
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── .gitignore
├── test-files.js
└── README.md
```

---

# 📡 Backend API Modules

The backend exposes REST-style APIs for the application's major modules.

```text
/api/auth
/api/profile
/api/doctor
/api/appointments
/api/files
/api/access
/api/consultation
/api/reviews
/api/notifications
```

These endpoints allow the React frontend to communicate with the Node.js/Express backend.

---

# 🗄️ Main Application Entities

The MySQL database supports multiple connected healthcare entities.

```text
Users
│
├── Patient Profiles
│
└── Doctor Profiles


Doctors
│
├── Schedules
├── Appointment Slots
├── Appointments
├── Record Access Requests
└── Consultation Notes


Patients
│
├── Appointments
├── Medical Records
├── Record Permissions
├── Consultations
└── Reviews


Platform
│
├── Notifications
├── Reviews
└── Administrative Data
```

These relationships allow the different modules of the application to work together.

---

# ⚙️ Installation & Local Setup

## Prerequisites

Install:

* Node.js
* npm
* MySQL
* Git

---

## 1. Clone the Repository

```bash
git clone https://github.com/karthikp2137/Hospital-Secure-File-Access-System.git

cd Hospital-Secure-File-Access-System
```

---

## 2. Install Backend Dependencies

```bash
cd backend
npm install
```

---

## 3. Configure Environment Variables

Create a `.env` file inside the backend directory.

Example:

```env
DB_HOST=your_database_host
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_NAME=your_database_name

JWT_SECRET=your_jwt_secret
```

Add any additional email or application configuration required by the backend.

> Never commit passwords, database credentials, JWT secrets, email credentials, API keys, or other sensitive values to GitHub.

---

## 4. Configure MySQL

Create the required MySQL database and run the database setup/migration scripts included with the project.

---

## 5. Start the Backend

```bash
cd backend
npm start
```

Use the development command configured in `package.json` if running the project in development mode.

---

## 6. Install Frontend Dependencies

Open another terminal:

```bash
cd frontend
npm install
```

---

## 7. Start the Frontend

```bash
npm run dev
```

Open the local development URL displayed by Vite.

---

# 🔒 Security Features

The project incorporates several security and access-control mechanisms, including:

* Password hashing using bcrypt
* JWT-based authentication
* User-role-aware functionality
* Protected backend APIs
* Authorization checks
* Patient-controlled medical-record access
* File upload restrictions
* Access approval/rejection
* Permission revocation
* Environment-variable-based configuration

> This project is intended for educational and demonstration purposes. Additional security, privacy, auditing, infrastructure, and regulatory work would be required before handling real healthcare data in production.

---

# 🚀 Future Improvements

Possible improvements include:

* Medical-file encryption at rest
* Cloud object storage
* Multi-factor authentication
* More fine-grained Role-Based Access Control (RBAC)
* Expiring medical-record permissions
* Comprehensive audit logging
* Advanced doctor search and filtering
* Real-time notifications
* Video consultation
* Appointment reminders
* Calendar integration
* Payment integration
* Prescription management
* Electronic health-record integration
* Rate limiting
* Malware scanning for uploaded files
* Automated unit and integration testing
* Docker containerization
* CI/CD pipeline
* Production deployment
* Monitoring and centralized logging

---

# 🎯 Project Objectives

The project demonstrates the design and development of a full-stack healthcare management system where multiple healthcare workflows are integrated into a single platform.

The major objectives are to:

* Connect patients and doctors digitally
* Allow patients to discover doctors
* Manage doctor schedules and availability
* Allow appointment booking based on available slots
* Support appointment and consultation workflows
* Allow patients to maintain medical records
* Provide controlled doctor access to patient records
* Support doctor and patient profiles
* Provide notifications and reviews
* Support administrative and doctor-approval workflows
* Demonstrate authentication and authorization in a full-stack application

The project brings together **React frontend development, REST APIs, Node.js/Express backend development, MySQL database management, authentication, authorization, scheduling, file handling, and healthcare workflow design**.

---

# 👨‍💻 Author

**Karthik Putta**

GitHub: `karthikp2137`

---

# 📄 Disclaimer

This project was developed for educational and demonstration purposes.

It should not be considered compliant with HIPAA or any other healthcare-data regulation without additional work involving encryption, infrastructure security, privacy controls, auditing, regulatory compliance, data-retention policies, and professional security review.
