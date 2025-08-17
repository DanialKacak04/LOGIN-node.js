# Security Features Implementation Plan

## Overview

This document details the security features implementation for the JWT-based authentication system, including rate limiting, input validation, password security, and other essential security measures.

## Rate Limiting Implementation

### Express Rate Limit Configuration

```javascript
// In src/middleware/rateLimiter.js
const rateLimit = require('express-rate-limit');

// General API rate limiter
const generalLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
  message: {
    error: 'Too many requests from this IP, please try again later.'
  },
  standardHeaders: true, // Return rate limit info in the `RateLimit-*` headers
  legacyHeaders: false, // Disable the `X-RateLimit-*` headers
});

// Login rate limiter
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // limit each IP to 5 login requests per windowMs
  skipSuccessfulRequests: true, // Don't count successful logins
  message: {
    error: 'Too many login attempts from this IP, please try again after 15 minutes.'
  },
});

// Registration rate limiter
const registerLimiter = rateLimit({
  windowMs: 60 * 60 * 1000, // 1 hour
  max: 3, // limit each IP to 3 registration requests per windowMs
  message: {
    error: 'Too many registration attempts from this IP, please try again later.'
  },
});

// Password reset rate limiter
const passwordResetLimiter = rateLimit({
  windowMs: 60 * 60 * 1000, // 1 hour
  max: 3, // limit each IP to 3 password reset requests per windowMs
  message: {
    error: 'Too many password reset requests from this IP, please try again later.'
  },
});

module.exports = {
  generalLimiter,
  loginLimiter,
  registerLimiter,
  passwordResetLimiter
};
```

### Redis-based Rate Limiting (Advanced)

```javascript
// In src/middleware/redisRateLimiter.js
const redis = require('redis');
const dotenv = require('dotenv');

dotenv.config();

const redisClient = process.env.REDIS_URL 
  ? redis.createClient({ url: process.env.REDIS_URL })
  : redis.createClient({
      host: process.env.REDIS_HOST || 'localhost',
      port: process.env.REDIS_PORT || 6379
    });

redisClient.on('error', (err) => {
  console.error('Redis error:', err);
});

class RateLimiter {
  static async checkRateLimit(key, limit, windowMs) {
    try {
      const current = await redisClient.get(key);
      
      if (current === null) {
        // First request, set the key with expiration
        await redisClient.setex(key, windowMs / 1000, 1);
        return { allowed: true, remaining: limit - 1 };
      }
      
      const count = parseInt(current);
      
      if (count >= limit) {
        return { allowed: false, remaining: 0 };
      }
      
      // Increment the counter
      await redisClient.incr(key);
      return { allowed: true, remaining: limit - count - 1 };
    } catch (error) {
      console.error('Rate limiting error:', error);
      // Fail open - allow request if Redis is down
      return { allowed: true, remaining: limit };
    }
  }
  
  static middleware(limit, windowMs, keyPrefix) {
    return async (req, res, next) => {
      const key = `${keyPrefix}:${req.ip}`;
      
      const { allowed, remaining } = await this.checkRateLimit(key, limit, windowMs);
      
      res.set({
        'X-RateLimit-Limit': limit,
        'X-RateLimit-Remaining': remaining,
        'X-RateLimit-Reset': new Date(Date.now() + windowMs).toISOString()
      });
      
      if (!allowed) {
        return res.status(429).send({
          error: 'Too many requests, please try again later.'
        });
      }
      
      next();
    };
  }
}

module.exports = RateLimiter;
```

## Input Validation Implementation

### Joi Validation Schemas

```javascript
// In src/middleware/validation.js
const Joi = require('joi');

// Registration validation schema
const registerSchema = Joi.object({
  firstName: Joi.string()
    .min(2)
    .max(50)
    .required()
    .pattern(/^[a-zA-Z\s]+$/)
    .messages({
      'string.pattern.base': 'First name can only contain letters and spaces',
      'string.min': 'First name must be at least 2 characters',
      'string.max': 'First name cannot exceed 50 characters'
    }),
  lastName: Joi.string()
    .min(2)
    .max(50)
    .required()
    .pattern(/^[a-zA-Z\s]+$/)
    .messages({
      'string.pattern.base': 'Last name can only contain letters and spaces',
      'string.min': 'Last name must be at least 2 characters',
      'string.max': 'Last name cannot exceed 50 characters'
    }),
  email: Joi.string()
    .min(5)
    .max(255)
    .required()
    .email()
    .messages({
      'string.email': 'Please provide a valid email address'
    }),
  password: Joi.string()
    .min(8)
    .max(255)
    .required()
    .pattern(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]/)
    .messages({
      'string.pattern.base': 'Password must contain at least one uppercase letter, one lowercase letter, one number and one special character',
      'string.min': 'Password must be at least 8 characters long'
    })
});

// Login validation schema
const loginSchema = Joi.object({
  email: Joi.string()
    .min(5)
    .max(255)
    .required()
    .email(),
  password: Joi.string()
    .min(8)
    .max(255)
    .required()
});

// Password reset request schema
const passwordResetRequestSchema = Joi.object({
  email: Joi.string()
    .min(5)
    .max(255)
    .required()
    .email()
});

// Password reset schema
const passwordResetSchema = Joi.object({
  token: Joi.string()
    .required(),
  password: Joi.string()
    .min(8)
    .max(255)
    .required()
    .pattern(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]/)
});

// Profile update schema
const profileUpdateSchema = Joi.object({
  firstName: Joi.string()
    .min(2)
    .max(50)
    .pattern(/^[a-zA-Z\s]+$/),
  lastName: Joi.string()
    .min(2)
    .max(50)
    .pattern(/^[a-zA-Z\s]+$/)
}).min(1); // At least one field required

// Validation middleware
const validate = (schema) => {
  return (req, res, next) => {
    const { error } = schema.validate(req.body);
    if (error) {
      return res.status(400).send({
        error: error.details[0].message
      });
    }
    next();
  };
};

module.exports = {
  registerSchema,
  loginSchema,
  passwordResetRequestSchema,
  passwordResetSchema,
  profileUpdateSchema,
  validate
};
```

## Password Security Implementation

### Password Utilities

```javascript
// In src/utils/password.js
const bcrypt = require('bcryptjs');
const crypto = require('crypto');

class PasswordUtils {
  // Hash a password
  static async hashPassword(password) {
    const saltRounds = 12;
    return await bcrypt.hash(password, saltRounds);
  }
  
  // Compare password with hash
  static async comparePassword(password, hash) {
    return await bcrypt.compare(password, hash);
  }
  
  // Validate password strength
  static validatePasswordStrength(password) {
    const minLength = 8;
    const hasUpperCase = /[A-Z]/.test(password);
    const hasLowerCase = /[a-z]/.test(password);
    const hasNumbers = /\d/.test(password);
    const hasSpecialChar = /[@$!%*?&]/.test(password);
    
    if (password.length < minLength) {
      return {
        valid: false,
        message: 'Password must be at least 8 characters long'
      };
    }
    
    if (!hasUpperCase) {
      return {
        valid: false,
        message: 'Password must contain at least one uppercase letter'
      };
    }
    
    if (!hasLowerCase) {
      return {
        valid: false,
        message: 'Password must contain at least one lowercase letter'
      };
    }
    
    if (!hasNumbers) {
      return {
        valid: false,
        message: 'Password must contain at least one number'
      };
    }
    
    if (!hasSpecialChar) {
      return {
        valid: false,
        message: 'Password must contain at least one special character (@$!%*?&)'
      };
    }
    
    return {
      valid: true,
      message: 'Password meets all requirements'
    };
  }
  
  // Generate random password
  static generateRandomPassword(length = 12) {
    const charset = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789@$!%*?&';
    let password = '';
    
    for (let i = 0; i < length; i++) {
      const randomIndex = crypto.randomInt(0, charset.length);
      password += charset[randomIndex];
    }
    
    return password;
  }
}

module.exports = PasswordUtils;
```

## JWT Security Implementation

### JWT Utilities

```javascript
// In src/utils/jwt.js
const jwt = require('jsonwebtoken');
const dotenv = require('dotenv');

dotenv.config();

class JWTUtils {
  // Generate access token
  static generateAccessToken(payload) {
    return jwt.sign(payload, process.env.JWT_SECRET, {
      expiresIn: process.env.JWT_EXPIRES_IN || '15m'
    });
  }
  
  // Generate refresh token
  static generateRefreshToken(payload) {
    return jwt.sign(payload, process.env.JWT_SECRET, {
      expiresIn: process.env.JWT_REFRESH_EXPIRES_IN || '7d'
    });
  }
  
  // Verify token
  static verifyToken(token) {
    return jwt.verify(token, process.env.JWT_SECRET);
  }
  
  // Decode token without verification
  static decodeToken(token) {
    return jwt.decode(token);
  }
}

module.exports = JWTUtils;
```

## Additional Security Middleware

### Security Headers with Helmet

```javascript
// In src/middleware/securityHeaders.js
const helmet = require('helmet');

const securityHeaders = helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"],
      imgSrc: ["'self'", "data:", "https:"],
      connectSrc: ["'self'"],
      fontSrc: ["'self'", "https:", "data:"],
      objectSrc: ["'none'"],
      mediaSrc: ["'self'"],
      frameSrc: ["'none'"]
    }
  },
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
    preload: true
  },
  referrerPolicy: {
    policy: 'no-referrer'
  },
  permittedCrossDomainPolicies: {
    permittedPolicies: 'none'
  }
});

module.exports = securityHeaders;
```

### CORS Configuration

```javascript
// In src/middleware/cors.js
const cors = require('cors');
const dotenv = require('dotenv');

dotenv.config();

const corsOptions = {
  origin: process.env.CLIENT_URL || 'http://localhost:3000',
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: true,
  optionsSuccessStatus: 200
};

const corsMiddleware = cors(corsOptions);

module.exports = corsMiddleware;
```

### XSS Protection

```javascript
// In src/middleware/xssProtection.js
const xss = require('xss');

const sanitizeInput = (req, res, next) => {
  // Sanitize request body
  if (req.body) {
    for (const key in req.body) {
      if (typeof req.body[key] === 'string') {
        req.body[key] = xss(req.body[key]);
      }
    }
  }
  
  // Sanitize query parameters
  if (req.query) {
    for (const key in req.query) {
      if (typeof req.query[key] === 'string') {
        req.query[key] = xss(req.query[key]);
      }
    }
  }
  
  next();
};

module.exports = sanitizeInput;
```

## Authentication Security

### Secure Authentication Middleware

```javascript
// In src/middleware/auth.js
const jwt = require('jsonwebtoken');
const redis = require('redis');
const dotenv = require('dotenv');

dotenv.config();

// Redis client for token blacklisting
const redisClient = process.env.REDIS_URL 
  ? redis.createClient({ url: process.env.REDIS_URL })
  : redis.createClient({
      host: process.env.REDIS_HOST || 'localhost',
      port: process.env.REDIS_PORT || 6379
    });

redisClient.on('error', (err) => {
  console.error('Redis error:', err);
});

const authenticate = async (req, res, next) => {
  try {
    // Get token from header or cookie
    const token = req.header('Authorization')?.replace('Bearer ', '') || 
                  req.cookies.accessToken;
    
    if (!token) {
      return res.status(401).send({
        error: 'Access denied. No token provided.'
      });
    }
    
    // Check if token is blacklisted (if using Redis)
    if (redisClient.isOpen) {
      const isBlacklisted = await redisClient.get(`blacklist:${token}`);
      if (isBlacklisted) {
        return res.status(401).send({
          error: 'Token is no longer valid.'
        });
      }
    }
    
    // Verify token
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    if (error.name === 'JsonWebTokenError') {
      return res.status(400).send({
        error: 'Invalid token.'
      });
    }
    
    if (error.name === 'TokenExpiredError') {
      return res.status(401).send({
        error: 'Token has expired.'
      });
    }
    
    res.status(500).send({
      error: 'Internal server error.'
    });
  }
};

// Authorization middleware for specific roles (if needed)
const authorize = (...roles) => {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).send({
        error: 'Access denied. No user information.'
      });
    }
    
    if (!roles.includes(req.user.role)) {
      return res.status(403).send({
        error: 'Access denied. Insufficient permissions.'
      });
    }
    
    next();
  };
};

module.exports = {
  authenticate,
  authorize
};
```

## Session Security

### Session Management

```javascript
// In src/services/sessionService.js
const redis = require('redis');
const crypto = require('crypto');
const dotenv = require('dotenv');

dotenv.config();

const redisClient = process.env.REDIS_URL 
  ? redis.createClient({ url: process.env.REDIS_URL })
  : redis.createClient({
      host: process.env.REDIS_HOST || 'localhost',
      port: process.env.REDIS_PORT || 6379
    });

redisClient.on('error', (err) => {
  console.error('Redis error:', err);
});

class SessionService {
  // Create a new session
  static async createSession(userId, ipAddress, userAgent) {
    const refreshToken = crypto.randomBytes(40).toString('hex');
    
    // Store session in Redis with expiration
    const sessionData = {
      userId,
      ipAddress,
      userAgent,
      createdAt: new Date().toISOString()
    };
    
    const expiresInSeconds = parseInt(process.env.JWT_REFRESH_EXPIRES_IN) || 604800; // 7 days default
    
    await redisClient.setex(
      `session:${refreshToken}`,
      expiresInSeconds,
      JSON.stringify(sessionData)
    );
    
    return refreshToken;
  }
  
  // Validate refresh token
  static async validateRefreshToken(refreshToken) {
    try {
      const sessionData = await redisClient.get(`session:${refreshToken}`);
      return sessionData ? JSON.parse(sessionData) : null;
    } catch (error) {
      console.error('Error validating refresh token:', error);
      return null;
    }
  }
  
  // Remove session
  static async removeSession(refreshToken) {
    try {
      await redisClient.del(`session:${refreshToken}`);
      return true;
    } catch (error) {
      console.error('Error removing session:', error);
      return false;
    }
  }
  
  // Remove all user sessions
  static async removeAllUserSessions(userId) {
    // This would require a more complex implementation with Redis patterns
    // For simplicity, we'll just note that this would be implemented
    console.log(`Removing all sessions for user ${userId}`);
    return true;
  }
}

module.exports = SessionService;
```

## Environment Security

### Environment Configuration

```javascript
// In src/config/environment.js
const dotenv = require('dotenv');

// Load environment variables
dotenv.config();

// Validate required environment variables
const requiredEnvVars = [
  'JWT_SECRET',
  'DB_HOST',
  'DB_USER',
  'DB_PASSWORD',
  'DB_NAME'
];

const missingEnvVars = requiredEnvVars.filter(envVar => !process.env[envVar]);

if (missingEnvVars.length > 0) {
  console.error('Missing required environment variables:', missingEnvVars);
  process.exit(1);
}

// Environment-specific configurations
const config = {
  development: {
    logging: true,
    debug: true
  },
  production: {
    logging: false,
    debug: false
  },
  test: {
    logging: false,
    debug: true
  }
};

module.exports = config[process.env.NODE_ENV || 'development'];
```

## Security Best Practices Summary

1. **Password Security**
   - Use bcrypt with appropriate salt rounds
   - Enforce strong password policies
   - Never log passwords or tokens

2. **Token Security**
   - Use HttpOnly, Secure, and SameSite cookies
   - Implement token blacklisting for logout
   - Use short expiration times for access tokens
   - Use longer expiration times for refresh tokens

3. **Input Validation**
   - Validate all user inputs
   - Sanitize inputs to prevent XSS
   - Use parameterized queries to prevent SQL injection

4. **Rate Limiting**
   - Implement rate limiting on authentication endpoints
   - Use exponential backoff for repeated failures
   - Monitor and alert on unusual activity

5. **Additional Security Measures**
   - Use Helmet.js for security headers
   - Implement CORS properly
   - Use HTTPS in production
   - Keep dependencies updated
   - Implement proper error handling
   - Log security events

This security implementation provides a comprehensive approach to protecting the authentication system from common vulnerabilities and attacks.