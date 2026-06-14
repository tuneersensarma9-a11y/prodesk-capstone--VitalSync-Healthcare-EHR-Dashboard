# prodesk-capstone--VitalSync-Healthcare-EHR-Dashboard
An Electronic Health Record (EHR) and hospital management interface.

## Overview

VitalSync is a healthcare management platform that helps doctors and patients manage medical information digitally. The system acts as an Electronic Health Record (EHR) dashboard where patients can book appointments, view their medical history, and access prescriptions, while doctors can manage patient records, appointments, and treatment information.

The main goal of this project is to reduce the dependency on paper-based records and provide a simple, secure, and organized way to manage healthcare data.

---

## Track

**Fullstack Development**

---

## Tech Stack

### Frontend
- React.js
- Vite
- Tailwind CSS
- React Router DOM

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas
- Mongoose

### Authentication
- JWT (JSON Web Tokens)
- bcrypt.js

### Real-Time Features
- Socket.IO

### Deployment
- Frontend: Vercel
- Backend: Render
- Database: MongoDB Atlas

### Version Control
- Git & GitHub

---

## Why VitalSync?

In many clinics and hospitals, patient information is still scattered across different systems or maintained manually. This can make appointment management and record tracking difficult.

VitalSync aims to solve these problems by providing:

- Centralized patient records
- Easy appointment scheduling
- Secure access based on user roles
- Quick access to prescriptions and medical history
- Real-time doctor availability updates

---

## Core Features

### Priority 1 (Must Have)

#### User Authentication
- Sign Up
- Login
- Secure password encryption
- JWT-based authentication

#### Role-Based Access Control
Different users will have different permissions:

**Doctor**
- View appointments
- Access patient records
- Create prescriptions
- Update availability

**Patient**
- Book appointments
- View prescriptions
- Access medical history
- Manage profile

#### Appointment Management
- Schedule appointments
- View upcoming appointments
- Cancel appointments
- Manage appointment status

#### Medical History Records
- Store patient medical information
- View previous treatments
- Maintain a timeline of medical history

---

### Priority 2 (Important)

#### Prescription Module
- Doctors can create prescriptions
- Patients can view prescriptions
- Prescription history is maintained

#### Real-Time Availability Tracking
- Doctors can mark themselves available/unavailable
- Availability updates instantly using Socket.IO

#### Profile Management
- Update personal information
- Emergency contact details
- Basic health information

---

### Priority 3 (Future Improvements)

#### Notifications
- Appointment reminders
- Prescription updates
- Schedule change alerts

#### Dashboard Analytics
- Total appointments
- Patient statistics
- Doctor activity overview

#### Search and Filters
- Search patient records
- Filter appointments
- Find prescriptions quickly

---

## User Flow

### Patient
1. Register/Login
2. Access dashboard
3. Book an appointment
4. View medical history
5. Check prescriptions

### Doctor
1. Login
2. View appointments
3. Access patient records
4. Add prescriptions
5. Update availability status

---

## Database Collections

### Users
- Name
- Email
- Password
- Role

### Doctors
- User ID
- Specialization
- Availability Status

### Patients
- User ID
- Age
- Gender
- Medical History

### Appointments
- Doctor ID
- Patient ID
- Date
- Time
- Status

### Prescriptions
- Doctor ID
- Patient ID
- Medicines
- Notes
- Date Issued

---

## Security

To ensure patient information remains protected, the application will include:

- Password hashing using bcrypt
- JWT authentication
- Protected routes
- Input validation
- Environment variables for sensitive credentials

---

## Future Scope

Some features that can be added later include:

- Video consultation support
- AI-based appointment recommendations
- Email and SMS reminders
- Medical report uploads
- Health analytics dashboard

---

## Expected Outcome

By the end of development, VitalSync will provide a complete healthcare dashboard that allows doctors and patients to manage appointments, prescriptions, and medical records efficiently through a secure and user-friendly platform.
