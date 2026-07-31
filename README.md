
# 🏥 Hospital Management & Secure Medical Record Access System

<p align="center">

![React](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB)
![Express](https://img.shields.io/badge/Backend-Express.js-000000)
![Node](https://img.shields.io/badge/Runtime-Node.js-339933)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1)
![JWT](https://img.shields.io/badge/Auth-JWT-red)
![AES256](https://img.shields.io/badge/Encryption-AES--256--GCM-purple)
![Tailwind](https://img.shields.io/badge/UI-TailwindCSS-38BDF8)

</p>

A full-stack healthcare platform that enables patients to discover doctors, book appointments, securely manage medical records, and collaborate with healthcare professionals through role-based access control and encrypted document storage.

---

# 📖 Overview

The system is built around three roles:

- 👤 Patient
- 👨‍⚕️ Doctor
- 👨‍💼 Administrator

Patients can search doctors, book appointments, upload medical records and decide which doctor can access those records.

Doctors can manage schedules, appointments, consultation notes and access patient records only after authorization.

Administrators verify doctors and manage the overall platform.

---

# ✨ Features

## 👤 Patient
- Secure Registration & Login
- Search Doctors
- View Doctor Profiles
- Book Appointments
- View Appointment History
- Upload Medical Records
- Grant / Revoke Medical Record Access
- Notifications
- Doctor Reviews

## 👨‍⚕️ Doctor
- Secure Login
- Profile Management
- Availability Scheduling
- Appointment Management
- Consultation Notes
- Request Record Access
- View Approved Medical Records
- Patient Management

## 👨‍💼 Admin
- Verify Doctors
- Manage Users
- Manage Appointments
- Platform Administration

---

# 🛠 Tech Stack

| Category | Technologies |
|----------|--------------|
| Frontend | React, Vite, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MySQL |
| Authentication | JWT |
| Password Security | bcrypt |
| File Upload | Multer |
| Email | Nodemailer |
| Encryption | AES-256-GCM |

---

# 🏗 System Architecture

```text
             React Frontend
                    │
             Axios HTTP Requests
                    │
                    ▼
        Express.js REST API Server
                    │
      ┌─────────────┼─────────────┐
      │             │             │
 Authentication  Business Logic  File Module
      │             │             │
      └─────────────┼─────────────┘
                    │
                 MySQL
                    │
        Encrypted Medical Files
```

---

# 🔄 Complete Workflow

```text
Patient Registration
        │
        ▼
Doctor Registration
        │
        ▼
Admin Verification
        │
        ▼
Doctor Creates Schedule
        │
        ▼
Patient Searches Doctor
        │
        ▼
Books Appointment
        │
        ▼
Doctor Consultation
        │
        ▼
Patient Uploads Medical Record
        │
        ▼
AES-256-GCM Encryption
        │
        ▼
Encrypted Storage
        │
        ▼
Doctor Requests Access
        │
        ▼
Patient Approval
        │
        ▼
JWT + Permission Verification
        │
        ▼
Decrypt Record
        │
        ▼
Doctor Views Record
```

---

# 🔐 Authentication & Authorization

- JWT-based authentication
- bcrypt password hashing
- Protected API routes
- Role-based authorization
- Session validation
- Permission-based record sharing

---

# 🔒 Secure Medical Record Encryption

Medical records contain highly sensitive information. Every uploaded document is protected using **AES-256-GCM encryption** before being stored.

## Encryption Workflow

```text
Medical File Upload
        │
        ▼
Validate File
        │
        ▼
Generate Random IV
        │
        ▼
Encrypt using AES-256-GCM
        │
        ▼
Generate Authentication Tag
        │
        ▼
Store Encrypted File
        │
        ▼
Store Encryption Metadata
```

## Secure Access Workflow

```text
Doctor Requests Record
        │
        ▼
Patient Grants Permission
        │
        ▼
JWT Authentication
        │
        ▼
Permission Verification
        │
        ▼
Retrieve Encrypted File
        │
        ▼
Decrypt File
        │
        ▼
Secure Delivery
```

### Security Benefits

- Encryption at rest
- Permission-controlled access
- Data confidentiality
- Tamper detection with GCM authentication tag
- Secure transmission over HTTPS

---

# 📅 Appointment Management

```text
Patient
   │
Search Doctor
   │
View Schedule
   │
Select Slot
   │
Book Appointment
   │
Doctor Accepts
   │
Consultation
   │
Medical Record Generated
```

---

# 📂 Core Modules

- Authentication
- Patient Module
- Doctor Module
- Admin Module
- Doctor Verification
- Schedule Management
- Appointment Booking
- Appointment Management
- Consultation Notes
- Medical Records
- Secure File Access
- Notifications
- Reviews

---

# 📁 Project Structure

```text
Hospital-System
│
├── frontend
│   ├── components
│   ├── pages
│   ├── services
│   ├── assets
│   └── App.jsx
│
├── backend
│   ├── controllers
│   ├── routes
│   ├── middleware
│   ├── models
│   ├── config
│   ├── utils
│   └── server.js
│
└── database
```

---

# 📡 REST API Modules

| Module | Description |
|--------|-------------|
| Auth | Login & Registration |
| Patient | Patient operations |
| Doctor | Doctor operations |
| Admin | Admin management |
| Appointment | Booking & management |
| Schedule | Doctor availability |
| Medical Records | Upload & retrieval |
| Notifications | Alerts |
| Reviews | Ratings & feedback |

---

# 🚀 Installation

```bash
git clone <repository-url>

cd frontend
npm install
npm run dev

cd ../backend
npm install
npm start
```

---

# 🌍 Environment Variables

```env
PORT=
DB_HOST=
DB_USER=
DB_PASSWORD=
DB_NAME=

JWT_SECRET=

EMAIL_USER=
EMAIL_PASSWORD=

ENCRYPTION_MASTER_KEY=
```

---

# 🔮 Future Enhancements

- Video Consultation
- AI Health Assistant
- Cloud Storage
- Audit Logs
- Multi-Factor Authentication
- Digital Prescriptions
- Mobile Application

---

# 👨‍💻 Author

**Karthik Putta**

Built to demonstrate modern full-stack development, secure healthcare workflows, role-based authorization, appointment management, and encrypted medical record handling.
