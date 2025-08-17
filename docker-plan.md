# Docker Configuration Plan

## Overview

This document outlines the Docker configuration for the JWT-based login system with PostgreSQL database.

## Docker Services

### 1. Node.js Application Service

**Dockerfile**
```dockerfile
# Use Node.js 18 LTS as base image
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001
USER nextjs

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1

# Start application
CMD ["npm", "start"]
```

### 2. PostgreSQL Database Service

Using the official PostgreSQL image with custom configuration:
- Version: postgres:15-alpine
- Persistent volume for data storage
- Environment variables for configuration

### 3. NGINX Reverse Proxy Service

**Dockerfile**
```dockerfile
# Use official NGINX image
FROM nginx:alpine

# Copy custom configuration
COPY nginx.conf /etc/nginx/nginx.conf

# Expose ports
EXPOSE 80
EXPOSE 443
```

**nginx.conf**
```nginx
events {
    worker_connections 1024;
}

http {
    upstream app {
        server app:3000;
    }

    server {
        listen 80;
        server_name localhost;

        # Security headers
        add_header X-Frame-Options "SAMEORIGIN" always;
        add_header X-XSS-Protection "1; mode=block" always;
        add_header X-Content-Type-Options "nosniff" always;

        # Rate limiting
        limit_req_zone $binary_remote_addr zone=login:10m rate=10r/m;
        limit_req_zone $binary_remote_addr zone=register:10m rate=5r/m;

        location / {
            proxy_pass http://app;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location /api/auth/login {
            limit_req zone=login burst=5 nodelay;
            proxy_pass http://app;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location /api/auth/register {
            limit_req zone=register burst=3 nodelay;
            proxy_pass http://app;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

### 4. Redis Service (Optional)

Using the official Redis image:
- Version: redis:7-alpine
- Configuration for session storage
- Persistent volume for data

## Docker Compose Configuration

**docker-compose.yml**
```yaml
version: '3.8'

services:
  nginx:
    build:
      context: ./docker/nginx
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      - app
    volumes:
      - ./docker/nginx/nginx.conf:/etc/nginx/nginx.conf
    networks:
      - app-network

  app:
    build:
      context: .
      dockerfile: ./docker/app/Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DB_HOST=db
      - DB_PORT=5432
      - DB_NAME=authdb
      - DB_USER=postgres
      - DB_PASSWORD=postgres
      - JWT_SECRET=your-super-secret-jwt-key
      - JWT_EXPIRES_IN=900000
      - JWT_REFRESH_EXPIRES_IN=604800000
    depends_on:
      - db
    volumes:
      - .:/app
      - /app/node_modules
    networks:
      - app-network

  db:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_DB=authdb
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init-scripts:/docker-entrypoint-initdb.d
    networks:
      - app-network

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - app-network

volumes:
  postgres_data:
  redis_data:

networks:
  app-network:
    driver: bridge
```

## Development vs Production Configuration

### Development
- Hot reloading enabled
- Debug logging
- Local volume mounts
- Environment variables from .env file

### Production
- Multi-stage builds for smaller images
- HTTPS with SSL certificates
- Optimized logging
- Resource constraints
- Health checks enabled

## Environment Variables

**.env.example**
```env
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

# Email (for password reset)
EMAIL_SERVICE=smtp
EMAIL_USER=your-email@example.com
EMAIL_PASS=your-email-password
```

## Docker Network Configuration

- Custom bridge network for service communication
- Isolated network for security
- Defined service dependencies

## Volume Configuration

- Named volumes for PostgreSQL data persistence
- Named volumes for Redis data persistence
- Bind mounts for development code sharing

## Security Considerations

1. **Image Security**
   - Use official, minimal base images (Alpine)
   - Regular updates and security patches
   - Non-root user for application process

2. **Network Security**
   - Internal network for service communication
   - Port exposure limited to necessary services
   - Rate limiting at NGINX level

3. **Data Security**
   - Environment variables for secrets
   - Persistent volumes for database
   - No sensitive data in images

## Build Process

1. Build Node.js application image
2. Build NGINX reverse proxy image
3. Pull PostgreSQL and Redis images
4. Create volumes and networks
5. Start services with dependencies

## Deployment Process

1. Build images with docker-compose build
2. Configure environment variables
3. Start services with docker-compose up
4. Verify health checks pass
5. Access application through NGINX proxy

This Docker configuration provides a secure, scalable, and maintainable environment for the JWT-based login system with PostgreSQL database.