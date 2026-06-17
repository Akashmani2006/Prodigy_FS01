# Authentication System

## Overview

The Authentication System is a secure backend application developed using Node.js, Express.js, MongoDB, JWT, and bcryptjs. It provides user registration, login, and protected route functionality while ensuring password security through hashing and token-based authentication.

## Features

- User Registration
- User Login
- JWT Authentication
- Protected Routes
- Password Hashing using bcryptjs
- MongoDB Database Integration
- Secure API Endpoints
- Environment Variable Configuration

## Tech Stack

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas
- Mongoose

### Authentication
- JSON Web Token (JWT)
- bcryptjs

### API Testing
- Thunder Client

## Project Structure

```
Authentication System/
│
├── middleware/
│   └── authMiddleware.js
│
├── models/
│   └── User.js
│
├── routes/
│   └── authRoutes.js
│
├── .env
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

## Installation

### Clone Repository

```bash
git clone <repository-url>
```

### Navigate to Project Folder

```bash
cd Authentication-System
```

### Install Dependencies

```bash
npm install
```

### Configure Environment Variables

Create a `.env` file:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

### Start Server

```bash
node server.js
```

or

```bash
npx nodemon server.js
```

## API Endpoints

### Register User

```http
POST /api/auth/register
```

Request Body:

```json
{
  "name": "Akash",
  "email": "akash@gmail.com",
  "password": "123456"
}
```

### Login User

```http
POST /api/auth/login
```

Request Body:

```json
{
  "email": "akash@gmail.com",
  "password": "123456"
}
```

### Access Protected Profile Route

```http
GET /api/auth/profile
```

Header:

```http
Authorization: Bearer <JWT_TOKEN>
```

## Security Features

- Password hashing with bcryptjs
- JWT-based authentication
- Protected routes
- Secure environment variables
- Unauthorized access prevention

## Learning Outcomes

- Authentication & Authorization
- JWT Token Management
- Password Encryption
- Express Middleware
- MongoDB Integration
- REST API Development

## Internship Task

This project was developed as part of the Prodigy InfoTech Full Stack Web Development Internship – Task 01.

---
Developed by Akash M