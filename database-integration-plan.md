# PostgreSQL Database Integration Plan

## Overview

This document details the PostgreSQL database integration for the JWT-based authentication system, including schema design, connection management, and data access patterns.

## Database Schema Design

### 1. Users Table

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

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at);
```

### 2. Password Reset Tokens Table

```sql
CREATE TABLE password_reset_tokens (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    token VARCHAR(255) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    used BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_password_reset_tokens_token ON password_reset_tokens(token);
CREATE INDEX idx_password_reset_tokens_user_id ON password_reset_tokens(user_id);
CREATE INDEX idx_password_reset_tokens_expires_at ON password_reset_tokens(expires_at);
```

### 3. User Sessions Table (Optional)

```sql
CREATE TABLE user_sessions (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    refresh_token VARCHAR(255) NOT NULL,
    ip_address VARCHAR(45),
    user_agent TEXT,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_user_sessions_refresh_token ON user_sessions(refresh_token);
CREATE INDEX idx_user_sessions_user_id ON user_sessions(user_id);
```

## Database Connection Management

### Connection Configuration

```javascript
// In src/config/database.js
const { Pool } = require('pg');
const dotenv = require('dotenv');

dotenv.config();

const pool = new Pool({
  host: process.env.DB_HOST || 'localhost',
  port: process.env.DB_PORT || 5432,
  database: process.env.DB_NAME || 'authdb',
  user: process.env.DB_USER || 'postgres',
  password: process.env.DB_PASSWORD || 'postgres',
  max: 20, // Maximum number of clients in the pool
  idleTimeoutMillis: 30000, // Close idle clients after 30 seconds
  connectionTimeoutMillis: 2000, // Return an error after 2 seconds if connection could not be established
  ssl: process.env.NODE_ENV === 'production' ? true : false
});

// Handle connection errors
pool.on('error', (err) => {
  console.error('Unexpected error on idle client', err);
  process.exit(-1);
});

module.exports = {
  query: (text, params) => pool.query(text, params),
  getClient: () => pool.connect()
};
```

## Data Access Layer

### User Model

```javascript
// In src/models/User.js
const db = require('../config/database');
const bcrypt = require('bcryptjs');

class User {
  // Create a new user
  static async create(userData) {
    const { email, password, firstName, lastName } = userData;
    
    const result = await db.query(
      'INSERT INTO users (email, password_hash, first_name, last_name) VALUES ($1, $2, $3, $4) RETURNING id, email, first_name, last_name, created_at',
      [email, password, firstName, lastName]
    );
    
    return result.rows[0];
  }
  
  // Find user by email
  static async findByEmail(email) {
    const result = await db.query(
      'SELECT id, email, password_hash, first_name, last_name, is_verified FROM users WHERE email = $1',
      [email]
    );
    
    return result.rows[0];
  }
  
  // Find user by ID
  static async findById(id) {
    const result = await db.query(
      'SELECT id, email, first_name, last_name, is_verified, created_at FROM users WHERE id = $1',
      [id]
    );
    
    return result.rows[0];
  }
  
  // Update user profile
  static async update(id, updateData) {
    const { firstName, lastName } = updateData;
    
    const result = await db.query(
      'UPDATE users SET first_name = $1, last_name = $2, updated_at = CURRENT_TIMESTAMP WHERE id = $3 RETURNING id, email, first_name, last_name',
      [firstName, lastName, id]
    );
    
    return result.rows[0];
  }
  
  // Update user password
  static async updatePassword(id, newPassword) {
    const result = await db.query(
      'UPDATE users SET password_hash = $1, updated_at = CURRENT_TIMESTAMP WHERE id = $2 RETURNING id, email, first_name, last_name',
      [newPassword, id]
    );
    
    return result.rows[0];
  }
  
  // Delete user
  static async delete(id) {
    const result = await db.query(
      'DELETE FROM users WHERE id = $1 RETURNING id',
      [id]
    );
    
    return result.rowCount > 0;
  }
}

module.exports = User;
```

### Password Reset Token Model

```javascript
// In src/models/PasswordReset.js
const db = require('../config/database');

class PasswordReset {
  // Create a new password reset token
  static async create(tokenData) {
    const { userId, token, expiresAt } = tokenData;
    
    const result = await db.query(
      'INSERT INTO password_reset_tokens (user_id, token, expires_at) VALUES ($1, $2, $3) RETURNING id, user_id, token, expires_at, created_at',
      [userId, token, expiresAt]
    );
    
    return result.rows[0];
  }
  
  // Find token by token value
  static async findByToken(token) {
    const result = await db.query(
      'SELECT id, user_id, token, expires_at, used FROM password_reset_tokens WHERE token = $1 AND used = FALSE',
      [token]
    );
    
    return result.rows[0];
  }
  
  // Mark token as used
  static async markAsUsed(id) {
    const result = await db.query(
      'UPDATE password_reset_tokens SET used = TRUE WHERE id = $1 RETURNING id',
      [id]
    );
    
    return result.rowCount > 0;
  }
  
  // Delete token by ID
  static async deleteById(id) {
    const result = await db.query(
      'DELETE FROM password_reset_tokens WHERE id = $1 RETURNING id',
      [id]
    );
    
    return result.rowCount > 0;
  }
  
  // Delete expired tokens
  static async deleteExpired() {
    const result = await db.query(
      'DELETE FROM password_reset_tokens WHERE expires_at < CURRENT_TIMESTAMP RETURNING id'
    );
    
    return result.rowCount;
  }
}

module.exports = PasswordReset;
```

## Database Initialization Script

```sql
-- In init-scripts/init-db.sql
-- Create tables
CREATE TABLE IF NOT EXISTS users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    is_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS password_reset_tokens (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    token VARCHAR(255) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    used BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Create indexes
CREATE INDEX IF NOT EXISTS idx_users_email ON users(email);
CREATE INDEX IF NOT EXISTS idx_users_created_at ON users(created_at);
CREATE INDEX IF NOT EXISTS idx_password_reset_tokens_token ON password_reset_tokens(token);
CREATE INDEX IF NOT EXISTS idx_password_reset_tokens_user_id ON password_reset_tokens(user_id);
CREATE INDEX IF NOT EXISTS idx_password_reset_tokens_expires_at ON password_reset_tokens(expires_at);

-- Create updated_at trigger function
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ language 'plpgsql';

-- Create trigger for users table
CREATE TRIGGER update_users_updated_at BEFORE UPDATE
ON users FOR EACH ROW
EXECUTE FUNCTION update_updated_at_column();
```

## Database Connection Pool Management

### Connection Pool Monitoring

```javascript
// In src/services/databaseService.js
const db = require('../config/database');

class DatabaseService {
  // Get pool statistics
  static getPoolStats() {
    // Note: This is a simplified example. Actual implementation would depend on the pool library
    return {
      total: 0, // Total connections
      idle: 0,  // Idle connections
      active: 0 // Active connections
    };
  }
  
  // Close all connections
  static async closeConnections() {
    // Implementation depends on the pool library
    // This would typically be called during application shutdown
  }
  
  // Health check
  static async healthCheck() {
    try {
      const result = await db.query('SELECT 1');
      return result.rows.length > 0;
    } catch (error) {
      console.error('Database health check failed:', error);
      return false;
    }
  }
}

module.exports = DatabaseService;
```

## Database Migration Strategy

### Migration Approach

For this project, we'll use a simple migration approach:

1. **Version 1**: Initial schema creation (handled by init-db.sql)
2. **Version 2**: Add any additional tables or columns as needed
3. **Version 3**: Index optimizations or constraint changes

### Migration File Structure

```
migrations/
├── 001_initial_schema.sql
├── 002_add_user_sessions.sql
└── migration_runner.js
```

### Migration Runner

```javascript
// In migrations/migration_runner.js
const fs = require('fs');
const path = require('path');
const db = require('../src/config/database');

class MigrationRunner {
  static async runMigrations() {
    // Check if migrations table exists
    const migrationsTableExists = await this.checkMigrationsTable();
    
    if (!migrationsTableExists) {
      await this.createMigrationsTable();
    }
    
    // Get list of migration files
    const migrationFiles = fs.readdirSync(path.join(__dirname))
      .filter(file => file.endsWith('.sql') && file.match(/^\d+_.+\.sql$/))
      .sort();
    
    // Get already applied migrations
    const appliedMigrations = await this.getAppliedMigrations();
    
    // Apply pending migrations
    for (const file of migrationFiles) {
      const migrationName = file.replace('.sql', '');
      
      if (!appliedMigrations.includes(migrationName)) {
        console.log(`Applying migration: ${migrationName}`);
        await this.applyMigration(file, migrationName);
      }
    }
  }
  
  static async checkMigrationsTable() {
    try {
      await db.query('SELECT 1 FROM migrations LIMIT 1');
      return true;
    } catch (error) {
      return false;
    }
  }
  
  static async createMigrationsTable() {
    await db.query(`
      CREATE TABLE migrations (
        id SERIAL PRIMARY KEY,
        name VARCHAR(255) UNIQUE NOT NULL,
        applied_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
      )
    `);
  }
  
  static async getAppliedMigrations() {
    const result = await db.query('SELECT name FROM migrations ORDER BY id');
    return result.rows.map(row => row.name);
  }
  
  static async applyMigration(fileName, migrationName) {
    const migrationPath = path.join(__dirname, fileName);
    const migrationSql = fs.readFileSync(migrationPath, 'utf8');
    
    // Start transaction
    const client = await db.getClient();
    try {
      await client.query('BEGIN');
      
      // Apply migration
      await client.query(migrationSql);
      
      // Record migration
      await client.query(
        'INSERT INTO migrations (name) VALUES ($1)',
        [migrationName]
      );
      
      await client.query('COMMIT');
      console.log(`Migration ${migrationName} applied successfully`);
    } catch (error) {
      await client.query('ROLLBACK');
      console.error(`Failed to apply migration ${migrationName}:`, error);
      throw error;
    } finally {
      client.release();
    }
  }
}

module.exports = MigrationRunner;
```

## Database Security Considerations

1. **Connection Security**
   - Use connection pooling to limit connections
   - Enable SSL in production
   - Use environment variables for credentials

2. **Query Security**
   - Use parameterized queries to prevent SQL injection
   - Validate and sanitize all inputs
   - Limit database user permissions

3. **Data Security**
   - Never store passwords in plain text
   - Use proper indexing for performance
   - Regular cleanup of expired tokens

4. **Backup and Recovery**
   - Regular database backups
   - Point-in-time recovery setup
   - Disaster recovery plan

This database integration plan provides a solid foundation for the authentication system with PostgreSQL, including proper schema design, connection management, and security considerations.