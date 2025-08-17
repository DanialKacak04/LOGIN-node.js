# Authentication Logic Implementation Plan

## Overview

This document details the implementation of JWT-based authentication logic for user registration, login, logout, and password reset functionality.

## Core Components

### 1. User Registration

#### Flow
1. Validate user input (email, password, name)
2. Check if user already exists
3. Hash password using bcrypt
4. Create user in database
5. Send success response

#### Implementation Details
```javascript
// In src/controllers/authController.js
const register = async (req, res) => {
  try {
    // Validate input
    const { error } = validateRegister(req.body);
    if (error) return res.status(400).send(error.details[0].message);
    
    // Check if user exists
    const existingUser = await User.findByEmail(req.body.email);
    if (existingUser) {
      return res.status(400).send('User already registered.');
    }
    
    // Hash password
    const salt = await bcrypt.genSalt(10);
    const hashedPassword = await bcrypt.hash(req.body.password, salt);
    
    // Create user
    const user = await User.create({
      email: req.body.email,
      password: hashedPassword,
      firstName: req.body.firstName,
      lastName: req.body.lastName
    });
    
    // Generate JWT token
    const token = jwt.sign(
      { userId: user.id, email: user.email }, 
      process.env.JWT_SECRET, 
      { expiresIn: process.env.JWT_EXPIRES_IN }
    );
    
    // Send response
    res.status(201).send({
      token,
      user: {
        id: user.id,
        email: user.email,
        firstName: user.firstName,
        lastName: user.lastName
      }
    });
  } catch (error) {
    res.status(500).send('Internal Server Error');
  }
};
```

### 2. User Login

#### Flow
1. Validate user input (email, password)
2. Find user by email
3. Compare password with hashed password
4. Generate JWT access and refresh tokens
5. Set tokens in HttpOnly cookies
6. Send success response

#### Implementation Details
```javascript
// In src/controllers/authController.js
const login = async (req, res) => {
  try {
    // Validate input
    const { error } = validateLogin(req.body);
    if (error) return res.status(400).send(error.details[0].message);
    
    // Find user
    const user = await User.findByEmail(req.body.email);
    if (!user) {
      return res.status(400).send('Invalid email or password.');
    }
    
    // Validate password
    const validPassword = await bcrypt.compare(req.body.password, user.password);
    if (!validPassword) {
      return res.status(400).send('Invalid email or password.');
    }
    
    // Generate tokens
    const accessToken = jwt.sign(
      { userId: user.id, email: user.email }, 
      process.env.JWT_SECRET, 
      { expiresIn: process.env.JWT_EXPIRES_IN }
    );
    
    const refreshToken = jwt.sign(
      { userId: user.id, email: user.email }, 
      process.env.JWT_SECRET, 
      { expiresIn: process.env.JWT_REFRESH_EXPIRES_IN }
    );
    
    // Set cookies
    res.cookie('accessToken', accessToken, {
      httpOnly: true,
      secure: process.env.NODE_ENV === 'production',
      maxAge: parseInt(process.env.JWT_EXPIRES_IN)
    });
    
    res.cookie('refreshToken', refreshToken, {
      httpOnly: true,
      secure: process.env.NODE_ENV === 'production',
      maxAge: parseInt(process.env.JWT_REFRESH_EXPIRES_IN)
    });
    
    // Send response
    res.send({
      user: {
        id: user.id,
        email: user.email,
        firstName: user.firstName,
        lastName: user.lastName
      }
    });
  } catch (error) {
    res.status(500).send('Internal Server Error');
  }
};
```

### 3. User Logout

#### Flow
1. Clear JWT tokens from cookies
2. Add token to blacklist (if using Redis)
3. Send success response

#### Implementation Details
```javascript
// In src/controllers/authController.js
const logout = async (req, res) => {
  try {
    // Clear cookies
    res.clearCookie('accessToken');
    res.clearCookie('refreshToken');
    
    // If using Redis, add token to blacklist
    if (req.cookies.accessToken) {
      const expiresAt = new Date(parseInt(process.env.JWT_EXPIRES_IN));
      await redisClient.setex(
        `blacklist:${req.cookies.accessToken}`, 
        Math.ceil(expiresAt.getTime() / 1000), 
        'true'
      );
    }
    
    res.send('Logged out successfully');
  } catch (error) {
    res.status(500).send('Internal Server Error');
  }
};
```

### 4. Password Reset Request

#### Flow
1. Validate email input
2. Find user by email
3. Generate password reset token
4. Save token to database
5. Send email with reset link
6. Send success response

#### Implementation Details
```javascript
// In src/controllers/authController.js
const forgotPassword = async (req, res) => {
  try {
    // Validate input
    const { error } = validateEmail(req.body);
    if (error) return res.status(400).send(error.details[0].message);
    
    // Find user
    const user = await User.findByEmail(req.body.email);
    if (!user) {
      return res.status(400).send('User with this email does not exist.');
    }
    
    // Generate reset token
    const resetToken = crypto.randomBytes(32).toString('hex');
    const hashedToken = await bcrypt.hash(resetToken, 10);
    const expiresAt = new Date(Date.now() + 3600000); // 1 hour
    
    // Save token
    await PasswordReset.create({
      userId: user.id,
      token: hashedToken,
      expiresAt: expiresAt
    });
    
    // Send email
    const resetUrl = `${process.env.CLIENT_URL}/reset-password/${resetToken}`;
    await emailService.sendPasswordResetEmail(user.email, resetUrl);
    
    res.send('Password reset link sent to your email.');
  } catch (error) {
    res.status(500).send('Internal Server Error');
  }
};
```

### 5. Password Reset

#### Flow
1. Validate token and new password
2. Find user by token
3. Verify token is not expired
4. Hash new password
5. Update user password
6. Delete used token
7. Send success response

#### Implementation Details
```javascript
// In src/controllers/authController.js
const resetPassword = async (req, res) => {
  try {
    // Validate input
    const { error } = validateResetPassword(req.body);
    if (error) return res.status(400).send(error.details[0].message);
    
    // Find token
    const tokenRecord = await PasswordReset.findByToken(req.body.token);
    if (!tokenRecord) {
      return res.status(400).send('Invalid or expired token.');
    }
    
    // Check if token is expired
    if (tokenRecord.expiresAt < new Date()) {
      return res.status(400).send('Token has expired.');
    }
    
    // Verify token
    const validToken = await bcrypt.compare(req.body.token, tokenRecord.token);
    if (!validToken) {
      return res.status(400).send('Invalid or expired token.');
    }
    
    // Hash new password
    const salt = await bcrypt.genSalt(10);
    const hashedPassword = await bcrypt.hash(req.body.password, salt);
    
    // Update user password
    await User.updatePassword(tokenRecord.userId, hashedPassword);
    
    // Delete used token
    await PasswordReset.deleteById(tokenRecord.id);
    
    res.send('Password reset successfully.');
  } catch (error) {
    res.status(500).send('Internal Server Error');
  }
};
```

### 6. Authentication Middleware

#### JWT Verification
```javascript
// In src/middleware/auth.js
const authenticate = async (req, res, next) => {
  try {
    // Get token from header or cookie
    const token = req.header('Authorization')?.replace('Bearer ', '') || 
                  req.cookies.accessToken;
    
    if (!token) {
      return res.status(401).send('Access denied. No token provided.');
    }
    
    // Check if token is blacklisted (if using Redis)
    if (redisClient) {
      const isBlacklisted = await redisClient.get(`blacklist:${token}`);
      if (isBlacklisted) {
        return res.status(401).send('Token is no longer valid.');
      }
    }
    
    // Verify token
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    res.status(400).send('Invalid token.');
  }
};
```

### 7. User Profile Management

#### Get Profile
```javascript
// In src/controllers/userController.js
const getProfile = async (req, res) => {
  try {
    const user = await User.findById(req.user.userId);
    if (!user) {
      return res.status(404).send('User not found.');
    }
    
    res.send({
      id: user.id,
      email: user.email,
      firstName: user.firstName,
      lastName: user.lastName
    });
  } catch (error) {
    res.status(500).send('Internal Server Error');
  }
};
```

#### Update Profile
```javascript
// In src/controllers/userController.js
const updateProfile = async (req, res) => {
  try {
    // Validate input
    const { error } = validateUpdateProfile(req.body);
    if (error) return res.status(400).send(error.details[0].message);
    
    // Update user
    const user = await User.update(req.user.userId, {
      firstName: req.body.firstName,
      lastName: req.body.lastName
    });
    
    res.send({
      id: user.id,
      email: user.email,
      firstName: user.firstName,
      lastName: user.lastName
    });
  } catch (error) {
    res.status(500).send('Internal Server Error');
  }
};
```

## Validation Schemas

### Registration Validation
```javascript
// In src/middleware/validation.js
const validateRegister = (data) => {
  const schema = Joi.object({
    firstName: Joi.string().min(2).max(50).required(),
    lastName: Joi.string().min(2).max(50).required(),
    email: Joi.string().min(5).max(255).required().email(),
    password: Joi.string().min(8).max(255).required()
      .pattern(new RegExp('^(?=.*[a-z])(?=.*[A-Z])(?=.*[0-9])(?=.*[!@#\$%\^&\*])'))
  });
  
  return schema.validate(data);
};
```

### Login Validation
```javascript
const validateLogin = (data) => {
  const schema = Joi.object({
    email: Joi.string().min(5).max(255).required().email(),
    password: Joi.string().min(8).max(255).required()
  });
  
  return schema.validate(data);
};
```

## Error Handling

### Custom Error Handler
```javascript
// In src/middleware/errorHandler.js
const errorHandler = (err, req, res, next) => {
  console.error(err);
  
  // Joi validation error
  if (err.isJoi) {
    return res.status(400).send(err.details[0].message);
  }
  
  // JWT error
  if (err.name === 'JsonWebTokenError') {
    return res.status(401).send('Invalid token.');
  }
  
  // Token expired
  if (err.name === 'TokenExpiredError') {
    return res.status(401).send('Token has expired.');
  }
  
  res.status(500).send('Internal Server Error');
};
```

## Security Considerations

1. **Password Security**
   - Minimum 8 characters with complexity requirements
   - bcrypt hashing with salt
   - No password logging

2. **Token Security**
   - HttpOnly cookies
   - Secure flag in production
   - Short expiration times
   - Token blacklisting for logout

3. **Input Validation**
   - Joi schema validation
   - Sanitization of user inputs
   - Rate limiting on authentication endpoints

4. **Additional Security**
   - Helmet.js for security headers
   - CORS configuration
   - Rate limiting middleware

This authentication logic implementation provides a secure, scalable solution for user authentication with JWT tokens, including all requested features.