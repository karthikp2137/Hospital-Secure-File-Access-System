# 🏥 Hospital Management & Secure Medical Record System

## Overview
A full-stack healthcare platform that connects **Patients**, **Doctors**, and **Administrators** through a secure and efficient medical management system. Patients can discover doctors, book appointments, upload medical records, and control access to those records. Doctors can manage schedules, appointments, consultation notes, and securely access patient records after authorization. Administrators oversee doctor verification and platform management.

The project is built using **React, Node.js, Express.js, MySQL, JWT, Tailwind CSS**, and is designed with a security-first approach by incorporating authentication, role-based authorization, password hashing, and encrypted medical record storage.

---

## Features

### 👤 Patient
- Register and login securely
- Search doctors by specialization
- View doctor profiles
- Book appointments
- View appointment history
- Upload medical records
- Grant/Revoke doctor access to records
- Receive notifications
- Submit doctor reviews

### 👨‍⚕️ Doctor
- Secure login
- Complete professional profile
- Set available schedules
- Manage appointments
- View assigned patients
- Add consultation notes
- Request access to patient records
- Access decrypted records after approval

### 👨‍💼 Admin
- Verify doctor registrations
- Manage doctors
- Monitor users
- Manage appointments
- Platform administration

---

## Tech Stack

### Frontend
- React
- Vite
- Tailwind CSS
- Axios

### Backend
- Node.js
- Express.js

### Database
- MySQL

### Security
- JWT Authentication
- bcrypt Password Hashing
- AES-256-GCM File Encryption
- Role-Based Access Control

---

## Project Workflow

1. Patient creates an account.
2. Doctor registers and waits for admin approval.
3. Admin verifies doctor.
4. Doctor creates available schedules.
5. Patient searches doctor.
6. Patient books appointment.
7. Doctor accepts consultation.
8. Patient uploads medical records.
9. Medical records are encrypted before storage.
10. Doctor requests record access.
11. Patient grants permission.
12. System decrypts records only for authorized access.
13. Doctor adds consultation notes.
14. Patient can review the doctor.

---

## Authentication

The application uses JWT-based authentication.

- User logs in
- Password verified using bcrypt
- JWT generated
- Token attached with every protected request
- Backend verifies token before serving data

Role-based authorization ensures only valid users can access their respective modules.

---

# 🔒 Secure Medical Record Encryption

Medical records are highly confidential. To protect them, every uploaded file is encrypted before being stored.

### Encryption Process

1. Patient uploads medical file.
2. Backend validates file type.
3. Random AES-256-GCM encryption key is generated.
4. File is encrypted.
5. Encrypted file is stored on server.
6. Encryption metadata (IV, authentication tag, file information) is stored securely.
7. Original plaintext file is discarded.

---

### Record Access Workflow

Doctor requests access

↓

Patient approves request

↓

JWT Authentication Verified

↓

Access Permission Verified

↓

Encrypted File Retrieved

↓

File Decrypted

↓

Medical Record Displayed

Only doctors with explicit patient permission can access decrypted records.

---

## Appointment Booking Workflow

Patient

↓

Search Doctor

↓

View Available Slots

↓

Book Appointment

↓

Doctor Confirmation

↓

Consultation

↓

Upload Medical Record

↓

Encrypted Storage

↓

Future Consultation

---

## Medical Record Management

Patients can:

- Upload reports
- View uploaded reports
- Manage permissions
- Remove records

Doctors can:

- Request record access
- View approved records
- Add consultation notes

---

## Notifications

The notification module informs users about:

- Appointment confirmation
- Appointment cancellation
- Record access approval
- Doctor approval
- Schedule updates

---

## Reviews

Patients can provide reviews after consultation.

Doctors can view ratings and feedback to improve service quality.

---

## Project Structure

```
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
│   ├── configs
│   ├── utils
│   └── server.js
│
└── database
    └── migrations
```

---

## Core Modules

- Authentication
- Patient Management
- Doctor Management
- Doctor Approval
- Doctor Scheduling
- Appointment Booking
- Appointment Management
- Consultation Notes
- Medical Records
- Secure Record Access
- Notifications
- Reviews
- Admin Dashboard

---

## Security Features

- JWT Authentication
- bcrypt Password Hashing
- AES-256-GCM File Encryption
- Authorization Middleware
- Role-Based Access Control
- Secure API Endpoints
- Permission-Based Record Sharing
- Input Validation

---

## Installation

```bash
git clone <repository-url>

cd frontend
npm install

cd ../backend
npm install
```

Run frontend

```bash
npm run dev
```

Run backend

```bash
npm start
```

---

## Environment Variables

Backend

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

## Future Enhancements

- Video consultation
- Real-time chat
- AI-assisted diagnosis
- Cloud storage integration
- Multi-factor authentication
- Audit logs
- Prescription generation
- Mobile application

---

## Learning Outcomes

- Full-stack application development
- REST API design
- JWT authentication
- Secure password storage
- MySQL database design
- Role-based authorization
- Appointment management
- Medical record management
- Secure file encryption
- Modern React development

---

## Author

**Karthik Putta**

Built as a full-stack healthcare management platform focusing on secure medical record management, appointment scheduling, and role-based access control.
