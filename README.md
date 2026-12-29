# Summer Sports Excellence — Server

The backend API for a summer sports camp platform: class catalogue, student enrolment, instructor and admin management, and Stripe card payments — built with Express and the native MongoDB driver.

## Overview

A single-file Express server (`index.js`) backed by MongoDB collections for `classes`, `users`, `selectedClasses`, and `collectedPayment`. Authentication uses JWT bearer tokens verified by middleware; payments are processed through Stripe PaymentIntents. A `vercel.json` is included for serverless deployment.

## Features

- **Class catalogue** — list all classes, approved classes, instructor classes, and classes by instructor email.

- **Class management** — instructors add classes; admins approve/deny classes and send feedback (`updateStatus`, `classFeedbackUpdate`).

- **Enrolment flow** — students select classes, view their selected classes, remove selections, and see enrolled classes after payment.

- **Payments** — Stripe PaymentIntent creation for card checkout, with payment history stored per student.

- **Users & roles** — user registration, instructor listing, and role checks (`isAdmin`, `isInstructor`, `isUser`) with admin role updates.

- **JWT authentication** — token issuing endpoint plus a `jwtVerify` middleware protecting user, payment, and enrolment routes.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Runtime | Node.js |
| Framework | Express 4 |
| Database | MongoDB (native driver) |
| Auth | JSON Web Tokens |
| Payments | Stripe |
| Deployment | Vercel (`vercel.json`) |

## API Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/jwt` | Issue a JWT |
| `GET` | `/allClasses` | All classes |
| `GET` | `/approvedClasses` | Approved classes only |
| `GET` | `/allInstructorsClasses` | Classes with instructor info |
| `POST` | `/addclass` | Add a class (instructor) |
| `GET` | `/allClasses/:email` | Classes by instructor email |
| `PUT` | `/updateStatus/:id` | Approve/deny a class (admin) |
| `PUT` | `/classFeedbackUpdate/:id` | Send class feedback (admin) |
| `POST` | `/selectedClass/:id` | Select a class |
| `GET` | `/selectedClasses/:email` | Selected classes for a student 🔒 |
| `DELETE` | `/deleteSelectedClass/:id` | Remove a selected class 🔒 |
| `GET` | `/enrolledClass/:email` | Enrolled (paid) classes 🔒 |
| `POST` | `/createPaymentIntent` | Create a Stripe PaymentIntent 🔒 |
| `GET` | `/single_course_for_payment/:id` | Class details for payment |
| `POST` | `/payment` | Record a completed payment 🔒 |
| `POST` | `/users` | Register a user |
| `GET` | `/allUsers` | All users 🔒 |
| `GET` | `/instructors` | All instructors |
| `GET` | `/isAdmin/:email` | Admin role check 🔒 |
| `GET` | `/isInstructor/:email` | Instructor role check |
| `GET` | `/isUser/:email` | Student role check |
| `PUT` | `/adminRoleUpdate/:id` | Update a user role (admin) |

🔒 = requires a valid JWT in the `Authorization: Bearer <token>` header.

## Getting Started

### Prerequisites

- Node.js and npm

- A MongoDB Atlas cluster

- A Stripe account (secret key)

### Installation

```bash
git clone https://github.com/aliashraftamim/summer-sports-excellence-server.git
cd summer-sports-excellence-server
npm install
```

### Environment Variables

Copy `.env.example` to `.env` and fill in your own values:

```env
PORT=5000
DB_USER=<mongodb-username>
DB_PASS=<mongodb-password>
JWT_TOKEN=change-me
PAYMENT_METHOD_PK=<stripe-secret-key>
```

### Run

```bash
npm start
```

The server listens on `PORT` (default `5000`); `GET /` returns a health-check message.

## Project Structure

```text
.
├── index.js      # Express app, JWT middleware, all routes, MongoDB setup
├── package.json
└── vercel.json   # Vercel serverless deployment config
```
