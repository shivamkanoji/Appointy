# Appointy – Doctor Appointment Management System

A full-stack MERN web application that simplifies doctor appointment booking and management through dedicated Patient, Doctor, and Admin portals.

## Overview

Appointy provides a centralized platform where patients can explore doctors, book appointments, manage their profiles, and make online payments. Doctors can manage their appointments and profiles, while administrators can manage doctors and monitor platform activity.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt |
| API Requests | Axios |
| Image Storage | Cloudinary |
| Payments | Razorpay |
| Development | Vite, Nodemon |

## Key Features

### Patient Portal
- User registration and login.
- Browse doctors and filter by speciality.
- View doctor profiles and availability.
- Book appointments by selecting date and time.
- View and cancel appointments.
- Update personal profile and profile picture.
- Razorpay online payment integration.

### Doctor Portal
- Secure doctor login.
- View scheduled appointments.
- Cancel or complete appointments.
- Dashboard displaying appointment and patient statistics.
- Manage profile, consultation fees, address and availability.

### Admin Portal
- Admin authentication.
- Add new doctor profiles.
- View registered doctors.
- Manage doctor availability.
- View and cancel appointments.
- Dashboard displaying doctors, patients and appointment statistics.

## Project Structure

```text
Appointy/
├── admin/          # Admin and doctor dashboard
├── backend/        # Express.js REST API
├── frontend/       # Patient-facing React application
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/shivamkanoji/Appointy.git
cd Appointy
```

### 2. Backend setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory:

```env
PORT=4000
MONGODB_URI=mongodb://127.0.0.1:27017
JWT_SECRET=your_jwt_secret

ADMIN_EMAIL=your_admin_email
ADMIN_PASSWORD=your_admin_password

CURRENCY=INR

RAZORPAY_KEY_ID=your_razorpay_key
RAZORPAY_KEY_SECRET=your_razorpay_secret

CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret
```

Start the backend:

```bash
npm run server
```

### 3. Patient frontend setup

```bash
cd frontend
npm install
```

Create `frontend/.env`:

```env
VITE_BACKEND_URL=http://localhost:4000
VITE_RAZORPAY_KEY_ID=your_razorpay_key
```

Start the frontend:

```bash
npm run dev
```

### 4. Admin frontend setup

```bash
cd admin
npm install
```

Create `admin/.env`:

```env
VITE_BACKEND_URL=http://localhost:4000
```

Start the admin application using its development script.

## Environment Requirements

- Node.js and npm
- MongoDB
- Razorpay test credentials for online payment testing
- Cloudinary account for image uploads

Never commit `.env` files or expose API secrets.

## Original Project Attribution

This repository is adapted from the original Appointy project created by **Harshit Singh**.

Original repository: https://github.com/harshitsingh4321/Appointy

This repository is maintained by Shivam Kumar. Setup, local configuration, documentation and subsequent modifications are tracked separately from the original implementation.

## Developer

**Shivam Kumar**  
B.Tech – Computer Science and Engineering  
Maulana Azad National Institute of Technology (MANIT), Bhopal

GitHub: https://github.com/shivamkanoji

---

*This project is intended for learning, development and demonstration purposes. Configure and test external services before production use.*
