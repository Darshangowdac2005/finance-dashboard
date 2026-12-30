# Finance Dashboard Backend API

A Node.js and Express backend for managing financial records with role-based access control, dashboard analytics, spending insights, and rule-based anomaly detection.

## Features

### Core functionality
- User and role management for Viewer, Analyst, and Admin roles.
- Create, read, update, and delete financial records.
- Filtering and pagination for record queries.
- Dashboard summaries, trends, and category breakdowns.

### Insights and anomaly detection
- Time-based comparisons to highlight spending trends.
- Rule-based checks that flag unusual financial records.
- Dedicated endpoints for insights and detected anomalies.

## Tech stack

- Node.js
- Express 5
- MongoDB with Mongoose
- JSON Web Tokens (JWT)
- bcryptjs
- dotenv

## Project structure

The code is organised into routes, controllers, services, models, middleware, and database configuration to separate HTTP handling from business logic.

## Run locally

### Requirements

- Node.js and npm
- A MongoDB instance or MongoDB Atlas connection string

### 1. Clone the repository

```bash
git clone https://github.com/Darshangowdac2005/finance-dashboard.git
cd finance-dashboard
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the repository root:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=replace_with_a_long_random_secret
PORT=5000
NODE_ENV=development
```

Do not commit your real `.env` file or credentials.

### 4. Start the API

```bash
npm run dev
```

The server starts on port `5000` by default, or the port configured through `PORT`.

## API overview

| Endpoint | Purpose |
|---|---|
| `GET /health` | API health check |
| `/api/auth` | Authentication and user management |
| `/api/users` | User-related operations |
| `/api/records` | Financial record operations |
| `/api/dashboard` | Dashboard summaries and analytics |
| `/api/insights` | Spending insights |
| `/api/records/anomalies` | Rule-based anomaly results |
| `/api/dev` | Development utilities |

The API returns JSON responses. Refer to the route files for request bodies, query parameters, and authentication requirements.

## Important notes

- MongoDB must be reachable through `MONGO_URI` before the server starts.
- Protected routes require the expected JWT authentication.
- The anomaly checks are rule-based; they should not be represented as a trained fraud-detection model.
- Use development data for local testing. Do not place real financial or personal data in a public demo.

## Author

Darshan Gowda C.
