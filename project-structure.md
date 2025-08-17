# Project Structure Plan

## Overview

This document outlines the file and directory structure for the JWT-based login system with PostgreSQL database and Docker configuration.

## Root Directory Structure

```
auth-system/
├── docker/
│   ├── app/
│   │   └── Dockerfile
│   └── nginx/
│       ├── Dockerfile
│       └── nginx.conf
├── src/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   ├── config/
│   ├── app.js
│   └── server.js
├── tests/
│   ├── unit/
│   └── integration/
├── init-scripts/
├── docs/
├── .github/
│   └── workflows/
├── .env.example
├── .gitignore
├── docker-compose.yml
├── docker-compose.prod.yml
├── package.json
├── README.md
└── LICENSE
```

## Detailed Structure

### 1. Docker Directory
```
docker/
├── app/
│   └── Dockerfile          # Node.js application Dockerfile
└── nginx/
    ├── Dockerfile          # NGINX Dockerfile
    └── nginx.conf          # NGINX configuration
```

### 2. Source Code Directory
```
src/
├── app.js                  # Express application setup
├── server.js               # Server entry point
├── config/
│   ├── database.js         # Database configuration
│   ├── jwt.js              # JWT configuration
│   └── redis.js            # Redis configuration
├── controllers/
│   ├── authController.js   # Authentication logic
│   └── userController.js    # User management logic
├── middleware/
│   ├── auth.js             # Authentication middleware
│   ├── rateLimiter.js      # Rate limiting middleware
│   ├── validation.js      # Input validation middleware
│   └── errorHandler.js     # Error handling middleware
├── models/
│   ├── User.js             # User model
│   └── PasswordReset.js    # Password reset model
├── routes/
│   ├── authRoutes.js       # Authentication routes
│   └── userRoutes.js       # User routes
├── services/
│   ├── authService.js      # Authentication service
│   ├── emailService.js    # Email service for password reset
│   └── databaseService.js # Database service
├── utils/
    ├── password.js         # Password utilities
    ├── jwt.js              # JWT utilities
    └── logger.js           # Logging utilities
```

### 3. Tests Directory
```
tests/
├── unit/
│   ├── authController.test.js
│   ├── userController.test.js
│   ├── authService.test.js
│   └── passwordUtils.test.js
└── integration/
    ├── authAPI.test.js
    └── userAPI.test.js
```

### 4. Initialization Scripts
```
init-scripts/
└── init-db.sql             # Database initialization script
```

### 5. Documentation
```
docs/
├── api.md                  # API documentation
├── architecture.md          # System architecture
└── deployment.md            # Deployment guide
```

### 6. GitHub Actions
```
.github/
└── workflows/
    ├── ci.yml              # Continuous integration
    └── cd.yml              # Continuous deployment
```

## Key Files Content Overview

### package.json
```json
{
  "name": "jwt-auth-system",
  "version": "1.0.0",
  "description": "JWT-based authentication system with Node.js and PostgreSQL",
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  },
  "dependencies": {
    "express": "^4.18.2",
    "jsonwebtoken": "^9.0.0",
    "bcryptjs": "^2.4.3",
    "pg": "^8.11.0",
    "redis": "^4.6.7",
    "joi": "^17.9.2",
    "helmet": "^7.0.0",
    "cors": "^2.8.5",
    "express-rate-limit": "^6.7.0",
    "dotenv": "^16.1.4",
    "nodemailer": "^6.9.3",
    "winston": "^3.9.0"
  },
  "devDependencies": {
    "jest": "^29.5.0",
    "supertest": "^6.3.3",
    "nodemon": "^2.0.22"
  }
}
```

### .gitignore
```
node_modules/
.env
npm-debug.log
docker-compose.override.yml
*.log
.DS_Store
coverage/
.nyc_output/
.env*.local
```

### .env.example
```
# Application
NODE_ENV=development
PORT=3000

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=authdb
DB_USER=postgres
DB_PASSWORD=postgres

# JWT
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRES_IN=900000
JWT_REFRESH_EXPIRES_IN=604800000

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# Email
EMAIL_SERVICE=smtp
EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_USER=your-email@example.com
EMAIL_PASS=your-email-password
EMAIL_FROM=noreply@example.com
```

### README.md
```markdown
# JWT Authentication System

A complete JWT-based authentication system built with Node.js, Express, PostgreSQL, and Docker.

## Features

- User registration and login
- JWT token-based authentication
- Password reset functionality
- Rate limiting
- Input validation
- Docker containerization
- PostgreSQL database integration

## Prerequisites

- Docker and Docker Compose
- Node.js (for local development)

## Getting Started

1. Clone the repository
2. Copy .env.example to .env and configure
3. Run docker-compose up
4. Access the application at http://localhost

## API Endpoints

- POST /api/auth/register - User registration
- POST /api/auth/login - User login
- POST /api/auth/logout - User logout
- POST /api/auth/refresh - Token refresh
- POST /api/auth/forgot-password - Password reset request
- POST /api/auth/reset-password - Password reset
- GET /api/auth/profile - Get user profile
- PUT /api/auth/profile - Update user profile

## Development

- npm run dev - Start development server with hot reloading
- npm test - Run tests
- npm run test:watch - Run tests in watch mode
```

This project structure provides a scalable and maintainable foundation for the JWT-based authentication system with all necessary components for development, testing, and deployment.