# Testing Plan for JWT Authentication System

## Overview

This document outlines the testing strategy for the JWT-based authentication system with Node.js, PostgreSQL, and Docker.

## Testing Strategy

### 1. Unit Testing

#### Authentication Controller Tests
```javascript
// In tests/unit/authController.test.js
const request = require('supertest');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const app = require('../../src/app');
const User = require('../../src/models/User');
const PasswordReset = require('../../src/models/PasswordReset');

// Mock dependencies
jest.mock('../../src/models/User');
jest.mock('../../src/models/PasswordReset');
jest.mock('bcryptjs');
jest.mock('jsonwebtoken');

describe('Auth Controller', () => {
  describe('POST /api/auth/register', () => {
    it('should register a new user successfully', async () => {
      // Mock user creation
      User.findByEmail.mockResolvedValue(null);
      bcrypt.hash.mockResolvedValue('hashedPassword');
      User.create.mockResolvedValue({
        id: 1,
        email: 'test@example.com',
        firstName: 'Test',
        lastName: 'User'
      });
      jwt.sign.mockReturnValue('jwtToken');

      const response = await request(app)
        .post('/api/auth/register')
        .send({
          firstName: 'Test',
          lastName: 'User',
          email: 'test@example.com',
          password: 'Password123!'
        });

      expect(response.status).toBe(201);
      expect(response.body.user.email).toBe('test@example.com');
    });

    it('should return 400 if user already exists', async () => {
      // Mock existing user
      User.findByEmail.mockResolvedValue({ email: 'test@example.com' });

      const response = await request(app)
        .post('/api/auth/register')
        .send({
          firstName: 'Test',
          lastName: 'User',
          email: 'test@example.com',
          password: 'Password123!'
        });

      expect(response.status).toBe(400);
    });

    it('should return 400 for invalid input', async () => {
      const response = await request(app)
        .post('/api/auth/register')
        .send({
          firstName: 'T',
          lastName: 'User',
          email: 'invalid-email',
          password: '123'
        });

      expect(response.status).toBe(400);
    });
  });

  describe('POST /api/auth/login', () => {
    it('should login user successfully', async () => {
      // Mock user and password validation
      User.findByEmail.mockResolvedValue({
        id: 1,
        email: 'test@example.com',
        password: 'hashedPassword'
      });
      bcrypt.compare.mockResolvedValue(true);
      jwt.sign.mockReturnValue('jwtToken');

      const response = await request(app)
        .post('/api/auth/login')
        .send({
          email: 'test@example.com',
          password: 'Password123!'
        });

      expect(response.status).toBe(200);
      expect(response.body.user.email).toBe('test@example.com');
    });

    it('should return 400 for invalid credentials', async () => {
      User.findByEmail.mockResolvedValue(null);

      const response = await request(app)
        .post('/api/auth/login')
        .send({
          email: 'test@example.com',
          password: 'wrongPassword'
        });

      expect(response.status).toBe(400);
    });
  });

  describe('POST /api/auth/forgot-password', () => {
    it('should send password reset email', async () => {
      User.findByEmail.mockResolvedValue({ id: 1, email: 'test@example.com' });
      PasswordReset.create.mockResolvedValue({ id: 1 });

      const response = await request(app)
        .post('/api/auth/forgot-password')
        .send({ email: 'test@example.com' });

      expect(response.status).toBe(200);
    });

    it('should return 400 if user not found', async () => {
      User.findByEmail.mockResolvedValue(null);

      const response = await request(app)
        .post('/api/auth/forgot-password')
        .send({ email: 'nonexistent@example.com' });

      expect(response.status).toBe(400);
    });
  });
});
```

#### User Model Tests
```javascript
// In tests/unit/userModel.test.js
const User = require('../../src/models/User');
const db = require('../../src/config/database');

jest.mock('../../src/config/database');

describe('User Model', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  describe('create', () => {
    it('should create a new user', async () => {
      const mockResult = {
        rows: [{
          id: 1,
          email: 'test@example.com',
          firstName: 'Test',
          lastName: 'User'
        }]
      };
      
      db.query.mockResolvedValue(mockResult);

      const userData = {
        email: 'test@example.com',
        password: 'hashedPassword',
        firstName: 'Test',
        lastName: 'User'
      };

      const result = await User.create(userData);

      expect(db.query).toHaveBeenCalledWith(
        'INSERT INTO users (email, password_hash, first_name, last_name) VALUES ($1, $2, $3, $4) RETURNING id, email, first_name, last_name, created_at',
        [userData.email, userData.password, userData.firstName, userData.lastName]
      );
      expect(result.email).toBe('test@example.com');
    });
  });

  describe('findByEmail', () => {
    it('should find user by email', async () => {
      const mockResult = {
        rows: [{
          id: 1,
          email: 'test@example.com',
          password_hash: 'hashedPassword'
        }]
      };
      
      db.query.mockResolvedValue(mockResult);

      const result = await User.findByEmail('test@example.com');

      expect(db.query).toHaveBeenCalledWith(
        'SELECT id, email, password_hash, first_name, last_name, is_verified FROM users WHERE email = $1',
        ['test@example.com']
      );
      expect(result.email).toBe('test@example.com');
    });

    it('should return undefined if user not found', async () => {
      const mockResult = { rows: [] };
      db.query.mockResolvedValue(mockResult);

      const result = await User.findByEmail('nonexistent@example.com');

      expect(result).toBeUndefined();
    });
  });
});
```

#### Password Utilities Tests
```javascript
// In tests/unit/passwordUtils.test.js
const PasswordUtils = require('../../src/utils/password');
const bcrypt = require('bcryptjs');

jest.mock('bcryptjs');

describe('Password Utilities', () => {
  describe('hashPassword', () => {
    it('should hash password correctly', async () => {
      bcrypt.hash.mockResolvedValue('hashedPassword');

      const result = await PasswordUtils.hashPassword('plainPassword');

      expect(bcrypt.hash).toHaveBeenCalledWith('plainPassword', 12);
      expect(result).toBe('hashedPassword');
    });
  });

  describe('comparePassword', () => {
    it('should compare password correctly', async () => {
      bcrypt.compare.mockResolvedValue(true);

      const result = await PasswordUtils.comparePassword('plainPassword', 'hashedPassword');

      expect(bcrypt.compare).toHaveBeenCalledWith('plainPassword', 'hashedPassword');
      expect(result).toBe(true);
    });
  });

  describe('validatePasswordStrength', () => {
    it('should validate strong password', () => {
      const result = PasswordUtils.validatePasswordStrength('Password123!');

      expect(result.valid).toBe(true);
    });

    it('should reject weak password', () => {
      const result = PasswordUtils.validatePasswordStrength('123');

      expect(result.valid).toBe(false);
    });
  });
});
```

### 2. Integration Testing

#### Authentication API Tests
```javascript
// In tests/integration/authAPI.test.js
const request = require('supertest');
const app = require('../../src/app');
const db = require('../../src/config/database');

describe('Authentication API', () => {
  beforeAll(async () => {
    // Setup test database
    await db.query('CREATE TABLE IF NOT EXISTS users (...)');
  });

  afterAll(async () => {
    // Clean up test database
    await db.query('DROP TABLE IF EXISTS users');
    await db.query('DROP TABLE IF EXISTS password_reset_tokens');
  });

  describe('User Registration', () => {
    it('should register a new user and return JWT token', async () => {
      const response = await request(app)
        .post('/api/auth/register')
        .send({
          firstName: 'John',
          lastName: 'Doe',
          email: 'john.doe@example.com',
          password: 'SecurePass123!'
        });

      expect(response.status).toBe(201);
      expect(response.body).toHaveProperty('token');
      expect(response.body.user.email).toBe('john.doe@example.com');
    });

    it('should not allow duplicate email registration', async () => {
      // First registration
      await request(app)
        .post('/api/auth/register')
        .send({
          firstName: 'John',
          lastName: 'Doe',
          email: 'john.doe@example.com',
          password: 'SecurePass123!'
        });

      // Second registration with same email
      const response = await request(app)
        .post('/api/auth/register')
        .send({
          firstName: 'Jane',
          lastName: 'Doe',
          email: 'john.doe@example.com',
          password: 'AnotherPass123!'
        });

      expect(response.status).toBe(400);
    });
  });

  describe('User Login', () => {
    it('should login existing user', async () => {
      // First register a user
      await request(app)
        .post('/api/auth/register')
        .send({
          firstName: 'John',
          lastName: 'Doe',
          email: 'john.doe@example.com',
          password: 'SecurePass123!'
        });

      // Then login
      const response = await request(app)
        .post('/api/auth/login')
        .send({
          email: 'john.doe@example.com',
          password: 'SecurePass123!'
        });

      expect(response.status).toBe(200);
      expect(response.body).toHaveProperty('user');
    });

    it('should reject invalid credentials', async () => {
      const response = await request(app)
        .post('/api/auth/login')
        .send({
          email: 'nonexistent@example.com',
          password: 'wrongpassword'
        });

      expect(response.status).toBe(400);
    });
  });

  describe('Password Reset Flow', () => {
    it('should request and reset password', async () => {
      // Register user
      await request(app)
        .post('/api/auth/register')
        .send({
          firstName: 'John',
          lastName: 'Doe',
          email: 'john.doe@example.com',
          password: 'SecurePass123!'
        });

      // Request password reset
      const resetRequest = await request(app)
        .post('/api/auth/forgot-password')
        .send({ email: 'john.doe@example.com' });

      expect(resetRequest.status).toBe(200);

      // In a real test, we would extract the token from the email
      // and test the reset password endpoint
      // This would require mocking the email service
    });
  });
});
```

### 3. Security Testing

#### Rate Limiting Tests
```javascript
// In tests/integration/rateLimiting.test.js
const request = require('supertest');
const app = require('../../src/app');

describe('Rate Limiting', () => {
  describe('Login Rate Limiting', () => {
    it('should limit login attempts', async () => {
      // Make 6 login attempts (limit is 5)
      for (let i = 0; i < 6; i++) {
        await request(app)
          .post('/api/auth/login')
          .send({
            email: 'test@example.com',
            password: 'wrongpassword'
          });
      }

      // The 6th attempt should be rate limited
      const response = await request(app)
        .post('/100)
        .expect('X-RateLimit-Remaining', '0');
    });
  });
});
```

#### JWT Security Tests
```javascript
// In tests/unit/jwtUtils.test.js
const jwt = require('jsonwebtoken');
const JWTUtils = require('../../src/utils/jwt');

jest.mock('jsonwebtoken');

describe('JWT Utilities', () => {
  const payload = { userId: 1, email: 'test@example.com' };
  const secret = 'test-secret';

  beforeEach(() => {
    process.env.JWT_SECRET = secret;
  });

  describe('generateAccessToken', () => {
    it('should generate access token', () => {
      jwt.sign.mockReturnValue('accessToken');

      const token = JWTUtils.generateAccessToken(payload);

      expect(jwt.sign).toHaveBeenCalledWith(
        payload,
        secret,
        { expiresIn: '15m' }
      );
      expect(token).toBe('accessToken');
    });
  });

  describe('verifyToken', () => {
    it('should verify valid token', () => {
      const decoded = { userId: 1, email: 'test@example.com' };
      jwt.verify.mockReturnValue(decoded);

      const result = JWTUtils.verifyToken('validToken');

      expect(jwt.verify).toHaveBeenCalledWith('validToken', secret);
      expect(result).toEqual(decoded);
    });

    it('should throw error for invalid token', () => {
      jwt.verify.mockImplementation(() => {
        throw new Error('Invalid token');
      });

      expect(() => {
        JWTUtils.verifyToken('invalidToken');
      }).toThrow('Invalid token');
    });
  });
});
```

## Test Environment Setup

### Jest Configuration
```javascript
// In jest.config.js
module.exports = {
  testEnvironment: 'node',
  collectCoverageFrom: [
    'src/**/*.js',
    '!src/config/**',
    '!src/server.js'
  ],
  coverageDirectory: 'coverage',
  coverageReporters: ['text', 'lcov'],
  setupFilesAfterEnv: ['<rootDir>/tests/setup.js'],
  testPathIgnorePatterns: [
    '/node_modules/',
    '/dist/'
  ]
};
```

### Test Setup File
```javascript
// In tests/setup.js
// Set environment variables for testing
process.env.NODE_ENV = 'test';
process.env.JWT_SECRET = 'test-secret';
process.env.DB_HOST = 'localhost';
process.env.DB_USER = 'testuser';
process.env.DB_PASSWORD = 'testpass';
process.env.DB_NAME = 'testdb';
```

## Docker Testing

### Docker Compose for Testing
```yaml
# In docker-compose.test.yml
version: '3.8'

services:
  app-test:
    build:
      context: .
      dockerfile: ./docker/app/Dockerfile.test
    environment:
      - NODE_ENV=test
      - DB_HOST=db-test
      - DB_USER=postgres
      - DB_PASSWORD=postgres
      - DB_NAME=authdb_test
    depends_on:
      - db-test
    volumes:
      - .:/app
      - /app/node_modules

  db-test:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=authdb_test
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
```

### Test Dockerfile
```dockerfile
# In docker/app/Dockerfile.test
FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install all dependencies including dev dependencies
RUN npm ci

# Copy application code
COPY . .

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001
USER nextjs

# Run tests
CMD ["npm", "test"]
```

## Continuous Integration Testing

### GitHub Actions Workflow
```yaml
# In .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:15-alpine
        env:
          POSTGRES_DB: authdb_test
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
    - uses: actions/checkout@v3

    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'

    - name: Install dependencies
      run: npm ci

    - name: Run tests
      run: npm test
      env:
        DB_HOST: localhost
        DB_USER: postgres
        DB_PASSWORD: postgres
        DB_NAME: authdb_test
        NODE_ENV: test

    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3
```

## Performance Testing

### Load Testing with Artillery
```yaml
# In tests/performance/auth-load-test.yml
config:
  target: 'http://localhost:3000'
  phases:
    - duration: 60
      arrivalRate: 10
  defaults:
    headers:
      content-type: 'application/json'

scenarios:
  - name: "User Registration"
    flow:
      - post:
          url: "/api/auth/register"
          json:
            firstName: "Load"
            lastName: "Tester"
            email: "load{{ uuid() }}@example.com"
            password: "SecurePass123!"

  - name: "User Login"
    flow:
      - post:
          url: "/api/auth/login"
          json:
            email: "test@example.com"
            password: "SecurePass123!"
```

## Test Execution Commands

```bash
# Run all tests
npm test

# Run tests with coverage
npm run test:coverage

# Run tests in watch mode
npm run test:watch

# Run unit tests only
npm run test:unit

# Run integration tests only
npm run test:integration

# Run security tests
npm run test:security

# Run tests in Docker
docker-compose -f docker-compose.test.yml up --build

# Run performance tests
npx artillery run tests/performance/auth-load-test.yml
```

## Test Coverage Goals

1. **Unit Tests**: 80% coverage
   - Controllers: 90%
   - Models: 85%
   - Utilities: 95%
   - Middleware: 80%

2. **Integration Tests**: 70% coverage
   - API endpoints: 80%
   - Database operations: 75%
   - External service integrations: 60%

3. **Security Tests**: 90% coverage
   - Authentication flows: 100%
   - Authorization checks: 95%
   - Input validation: 100%
   - Rate limiting: 85%

## Quality Gates

1. **Minimum Coverage Thresholds**
   - Overall: 80%
   - Critical paths: 90%

2. **Security Requirements**
   - All security tests must pass
   - No critical or high severity vulnerabilities

3. **Performance Requirements**
   - API response time < 500ms for 95% of requests
   - System can handle 100 concurrent users

This comprehensive testing plan ensures the authentication system is robust, secure, and performs well under various conditions.