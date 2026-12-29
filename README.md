# Library Management System

A full-stack web application designed to simplify library operations by managing books, students, borrowing requests, book availability and return records through separate Student and Admin dashboards.

## Overview

The **Library Management System** is a web-based application developed using React.js, Node.js, Express.js and MongoDB.

The system provides two types of users:

- **Students:** Can register, log in, browse available books, request books, view borrowed books and track their borrowing history.
- **Admin:** Can manage books, monitor registered students, handle borrowing requests and manage book availability.

The application aims to make library operations more organised, accessible and efficient.

## Key Features

### Student Module

- Student registration and login.
- Browse all available books.
- View book details, authors, genres and available copies.
- Submit book borrowing requests.
- View approved pickup requests and generated pickup tokens.
- Track currently borrowed books.
- View borrowing and return history.
- Return borrowed books.

### Admin Module

- Admin login and dashboard.
- Add new books to the library.
- View and manage the book collection.
- Update book information and stock availability.
- View registered students.
- View incoming borrowing requests.
- Approve or reject book requests.
- Generate pickup tokens and pickup deadlines for approved requests.
- Manage the book checkout process.

### Library Management

- Centralised storage of library records.
- Track available book copies.
- Maintain student borrowing records.
- Store borrowing requests and their statuses.
- Maintain book return history.

## Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development and user interface |
| Tailwind CSS | Styling and responsive layouts |
| Node.js | Backend runtime environment |
| Express.js | Backend API development |
| MongoDB | Database for storing application data |
| Mongoose | MongoDB object modelling and database operations |
| bcrypt.js | Password hashing and verification |
| JavaScript | Application logic |
| REST APIs | Communication between frontend and backend |

## System Architecture

The application follows a three-tier architecture:

1. **Presentation Layer – React.js:** Provides the interface through which students and administrators interact with the system.
2. **Application Layer – Node.js and Express.js:** Handles user authentication, book operations, borrowing requests and other application logic.
3. **Database Layer – MongoDB:** Stores user information, book details, borrowing requests and transaction records.

### Application Flow

```text
             USER
               |
               v
       REACT FRONTEND
               |
               v
       EXPRESS.JS API
               |
               v
          NODE.JS
               |
               v
          MONGOOSE
               |
               v
          MONGODB
               |
               v
       DATABASE RESPONSE
               |
               v
       REACT FRONTEND
```

## Project Structure

```text
library-system/
│
├── backend/
│   ├── models/
│   │   ├── Book.js
│   │   ├── User.js
│   │   └── Request.js
│   │
│   ├── routes/
│   │   ├── auth.js
│   │   ├── books.js
│   │   └── requests.js
│   │
│   ├── server.js
│   ├── package.json
│   └── .env
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── admin/
│   │   ├── common/
│   │   └── student/
│   │
│   ├── contexts/
│   │   └── LibraryContext.jsx
│   │
│   ├── pages/
│   │   ├── AuthPage.jsx
│   │   └── HomePage.jsx
│   │
│   ├── utils/
│   ├── App.js
│   ├── App.css
│   └── index.js
│
├── package.json
├── package-lock.json
├── tailwind.config.js
└── README.md
```

## Database Design

The application uses MongoDB to maintain its records.

The main collections are:

| Collection | Description |
|---|---|
| `users` | Stores student and admin details, password hashes, borrowed books and return history. |
| `books` | Stores book titles, authors, genres, publication years, available copies and cover images. |
| `requests` | Stores borrowing requests, student details, request status, pickup tokens and deadlines. |

### Main Database Models

**1. User Model**

Stores:
- Name
- Email
- Hashed password
- User role (Student/Admin)
- Borrowed book records
- Return history

**2. Book Model**

Stores:
- Book title
- Author
- Genre
- Publication year
- Available copies
- Cover image URL

**3. Request Model**

Stores:
- Book ID and title
- Student ID and name
- Request status
- Request date
- Pickup token
- Pickup deadline

## Application Workflow

1. **Registration:** Users create an account by providing their details. Passwords are hashed before being stored in the database.
2. **Login:** The system verifies the user's credentials and role before displaying the appropriate dashboard.
3. **Book Browsing:** Students can view the books stored in the library database.
4. **Borrow Request:** Students submit requests for books with available copies.
5. **Request Management:** Administrators review incoming requests and approve or reject them.
6. **Book Approval:** Approved requests receive a six-digit pickup token and a pickup deadline.
7. **Book Checkout:** The administrator issues the book, updates its availability and records the student's borrowing details.
8. **Book Return:** Students can return borrowed books, after which the system updates book availability and borrowing history.

## Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- [Node.js](https://nodejs.org/)
- npm (included with Node.js)
- [MongoDB Atlas](https://www.mongodb.com/products/platform/atlas) or a local MongoDB server
- [Visual Studio Code](https://code.visualstudio.com/)

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

Navigate to the project folder:

```bash
cd library-system
```

### 2. Install Frontend Dependencies

```bash
npm install
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `backend` folder.

Add the following variables:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_random_secret
CLIENT_ORIGINS=http://localhost:3000
```

**Important:**
- Replace the MongoDB URI with your actual MongoDB Atlas connection string.
- Replace the secret with a strong, randomly generated value.
- Never upload your `.env` file or database credentials to GitHub.
- Ensure the backend reads the database URI using `process.env.MONGODB_URI`.

### 5. Start the Backend Server

Open a terminal inside the `backend` folder:

```bash
node server.js
```

The backend runs at:

```text
http://localhost:5000
```

### 6. Start the Frontend

Open another terminal in the main project folder:

```bash
npm start
```

The React application runs at:

```text
http://localhost:3000
```

The frontend communicates with the backend through API requests.

## API Endpoints

The backend provides REST API endpoints for managing authentication, books and borrowing requests.

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/auth/users` | Retrieve registered users |
| PUT | `/api/auth/:id` | Update user information |

### Book APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/books` | Retrieve all books |
| POST | `/api/books` | Add a new book |
| PUT | `/api/books/:id` | Update book information |
| DELETE | `/api/books/:id` | Delete a book |

### Borrowing Request APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/requests` | Retrieve all borrowing requests |
| POST | `/api/requests` | Submit a new borrowing request |
| PUT | `/api/requests/:id` | Update request status and details |

## Deployment

The application can be deployed using separate hosting services for the frontend and backend, with MongoDB Atlas providing cloud database storage.

- **Frontend:** Vercel
- **Backend:** Node.js-compatible hosting platform
- **Database:** MongoDB Atlas

For cloud deployment, configure the required environment variables on the backend hosting platform and update the frontend API base URL to point to the deployed backend.

Both local development and the deployed application can use the same MongoDB Atlas database.

## Future Enhancements

Potential improvements include:

- JWT-based authentication and protected API routes.
- Role-based authorization at the backend level.
- Automated overdue book notifications.
- Fine calculation for late returns.
- Advanced book search and filtering.
- Book reservation and renewal functionality.
- Improved borrowing analytics and reports.
- Automated database backup and recovery.

## Conclusion

The Library Management System provides a centralised platform for managing library activities. By providing separate interfaces for students and administrators, it simplifies book management, borrowing requests, book checkout and return tracking.

The project demonstrates the use of full-stack web development technologies to build a practical database-driven application.

---

**Technologies:** React.js | Node.js | Express.js | MongoDB | Tailwind CSS