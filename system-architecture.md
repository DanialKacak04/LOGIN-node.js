# JWT-Based Login System Architecture

## System Overview

This document describes the architecture for a Node.js-based login system using JWT authentication with PostgreSQL database, containerized with Docker.

## Architecture Diagram

```mermaid
graph TD
    A[Client Applications] --> B[NGINX Reverse Proxy]
    B --> C[Node.js Authentication Service]
    C --> D[(PostgreSQL Database)]
    C --> E[Redis Cache - Optional]
    
    subgraph Docker Network
        B
        C
        D
        E
    end
    
    subgraph External
        A
    end
```

## Component Breakdown

### 1. Client Applications
- Web browsers
- Mobile applications
- API consumers

### 2. NGINX Reverse Proxy
- Handles SSL termination
- Routes requests to appropriate services
- Provides load balancing capabilities
- Adds security headers

### 3. Node.js Authentication Service
- Express.js web framework
- JWT-based authentication
- RESTful API endpoints
- User registration and management
- Password reset functionality

### 4. PostgreSQL Database
- Stores user credentials
- User profile information
- Session metadata
- Password reset tokens

### 5. Redis Cache (Optional)
- Store JWT blacklists for logout functionality
- Rate limiting data
- Session caching

## API Endpoints

### Authentication Endpoints
```
POST   /api/auth/register     # User registration
POST   /api/auth/login        # User login
POST   /api/auth/logout       # User logout
POST   /api/auth/refresh      # Token refresh
POST   /api/auth/forgot-password  # Password reset request
POST   /api/auth/reset-password   # Password reset
GET    /api/auth/profile      # Get user profile
PUT    /api/auth/profile      # Update user profile
```

## Data Models

### User Model
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    is_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Password Reset Token Model
```sql
CREATE TABLE password_reset_tokens (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    token VARCHAR(255) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    used BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## JWT Implementation Details

### Token Structure
- Access Token: Short-lived (15-30 minutes)
- Refresh Token: Long-lived (7-30 days)
- Tokens stored securely with HttpOnly cookies

### Token Payload
```json
{
  "userId": 123,
  "email": "user@example.com",
  "iat": 1516239022,
  "exp": 1516242622
}
```

## Security Features

1. **Password Security**
   - bcrypt hashing with salt
   - Minimum password strength requirements

2. **Rate Limiting**
   - Login attempt throttling
   - Registration rate limiting
   - Password reset request limiting

3. **Input Validation**
   - Email format validation
   - Password complexity validation
   - Sanitization of user inputs

4. **Additional Security**
   - CORS configuration
   - Helmet.js for security headers
   - CSRF protection
   - Secure cookie settings

## Docker Configuration

### Services
1. **Node.js App Service**
   - Built from custom Dockerfile
   - Environment variables for configuration
   - Health check endpoints

2. **PostgreSQL Service**
   - Official PostgreSQL image
   - Persistent data volume
   - Environment configuration

3. **NGINX Service**
   - Reverse proxy configuration
   - SSL termination
   - Static file serving

4. **Redis Service (Optional)**
   - Session storage
   - Cache layer

### Docker Compose Structure
```yaml
version: '3.8'
services:
  nginx:
    # Reverse proxy configuration
  app:
    # Node.js application
  db:
    # PostgreSQL database
  redis:
    # Optional cache layer
```

## Environment Variables

### Application Configuration
- `JWT_SECRET` - Secret key for JWT signing
- `JWT_EXPIRES_IN` - Access token expiration time
- `DB_HOST` - Database host
- `DB_PORT` - Database port
- `DB_NAME` - Database name
- `DB_USER` - Database user
- `DB_PASSWORD` - Database password

## Project Structure

```
project/
├── docker/
│   ├── nginx/
│   │   ├── Dockerfile
│   │   └── nginx.conf
│   └── app/
│       └── Dockerfile
├── src/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   └── app.js
├── tests/
├── docker-compose.yml
├── .env.example
└── package.json
```

## Development Workflow

1. Clone repository
2. Copy `.env.example` to `.env` and configure
3. Run `docker-compose up`
4. Access application at `http://localhost`

## Deployment Considerations

1. **Production Environment**
   - Use environment-specific configuration
   - Enable HTTPS with valid certificates
   - Set up proper logging and monitoring
   - Implement backup strategies for database

2. **Scaling**
   - Stateless application design
   - Load balancing with NGINX
   - Database connection pooling
   - Redis for shared session state

This architecture provides a secure, scalable, and maintainable JWT-based authentication system that can be easily deployed using Docker.