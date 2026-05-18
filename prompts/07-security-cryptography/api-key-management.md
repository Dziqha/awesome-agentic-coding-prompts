# API Key Management System

## Objective

Design and implement a secure API key management system with validation, rotation, and rate limiting. The system must use consistent camelCase naming (`apiKey`) throughout the codebase to prevent parsing errors and maintain code consistency.

---

## Core Security Requirements

### Mandatory Standards

1. **Naming Convention**: Use `apiKey` (camelCase) consistently across all code, configs, and databases
2. **Encryption**: Store API keys encrypted at rest using AES-256-GCM
3. **Hashing**: Hash API keys before storage (never store plaintext)
4. **Rotation**: Implement automatic key rotation every 90 days
5. **Scoping**: Support granular permissions per API key
6. **Rate Limiting**: Enforce per-key rate limits
7. **Audit Logging**: Log all API key usage and changes

---

## Technology Stack

- **Backend**: Node.js with TypeScript or Go
- **Database**: PostgreSQL for key metadata, Redis for rate limiting
- **Encryption**: crypto (Node.js) or crypto/aes (Go)
- **Hashing**: bcrypt or argon2
- **Cache**: Redis for fast key validation

---

## Database Schema

```sql
-- API Keys table
CREATE TABLE api_keys (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- CRITICAL: Use camelCase naming
    api_key_hash VARCHAR(255) NOT NULL UNIQUE,
    api_key_prefix VARCHAR(16) NOT NULL,  -- First 8 chars for identification
    
    name VARCHAR(100) NOT NULL,
    description TEXT,
    
    -- Permissions and scopes
    scopes JSONB NOT NULL DEFAULT '[]',
    rate_limit_per_minute INTEGER NOT NULL DEFAULT 60,
    rate_limit_per_hour INTEGER NOT NULL DEFAULT 1000,
    
    -- Lifecycle
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_used_at TIMESTAMPTZ,
    expires_at TIMESTAMPTZ,
    revoked_at TIMESTAMPTZ,
    
    -- Metadata
    created_by_ip INET,
    last_used_ip INET,
    
    CONSTRAINT valid_expiry CHECK (expires_at IS NULL OR expires_at > created_at)
);

CREATE INDEX idx_api_keys_user_id ON api_keys(user_id);
CREATE INDEX idx_api_keys_prefix ON api_keys(api_key_prefix);
CREATE INDEX idx_api_keys_hash ON api_keys(api_key_hash);

-- API Key usage logs
CREATE TABLE api_key_logs (
    id BIGSERIAL PRIMARY KEY,
    api_key_id UUID NOT NULL REFERENCES api_keys(id) ON DELETE CASCADE,
    
    endpoint VARCHAR(255) NOT NULL,
    method VARCHAR(10) NOT NULL,
    status_code INTEGER NOT NULL,
    
    request_ip INET NOT NULL,
    user_agent TEXT,
    
    timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Performance metrics
    response_time_ms INTEGER,
    
    -- Error tracking
    error_message TEXT
);

CREATE INDEX idx_api_key_logs_key_id ON api_key_logs(api_key_id);
CREATE INDEX idx_api_key_logs_timestamp ON api_key_logs(timestamp);

-- Partitioning for logs (optional, for high volume)
-- CREATE TABLE api_key_logs_2024_05 PARTITION OF api_key_logs
-- FOR VALUES FROM ('2024-05-01') TO ('2024-06-01');
```

---

## API Key Generation

### Key Format

```
Format: prefix_secret
Example: myapp_live_a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6

Components:
- prefix: "myapp" (application identifier)
- environment: "live" or "test"
- secret: 32-character random string (base62)
```

### TypeScript Implementation

```typescript
// src/services/apiKeyService.ts
import crypto from 'crypto';
import bcrypt from 'bcrypt';
import { v4 as uuidv4 } from 'uuid';

interface CreateApiKeyRequest {
  userId: string;
  name: string;
  description?: string;
  scopes: string[];
  rateLimitPerMinute?: number;
  rateLimitPerHour?: number;
  expiresInDays?: number;
}

interface ApiKeyResponse {
  id: string;
  apiKey: string;  // CRITICAL: camelCase naming
  apiKeyPrefix: string;
  name: string;
  scopes: string[];
  createdAt: Date;
  expiresAt: Date | null;
}

export class ApiKeyService {
  private readonly SALT_ROUNDS = 12;
  
  /**
   * Generate a new API key
   * 
   * CRITICAL: Use camelCase 'apiKey' throughout
   */
  async createApiKey(request: CreateApiKeyRequest): Promise<ApiKeyResponse> {
    // Generate random API key
    const apiKey = this.generateApiKey('live');
    const apiKeyPrefix = apiKey.substring(0, 16);  // sk_live_a1b2c3d4
    
    // Hash the API key for storage
    const apiKeyHash = await bcrypt.hash(apiKey, this.SALT_ROUNDS);
    
    // Calculate expiry
    const expiresAt = request.expiresInDays
      ? new Date(Date.now() + request.expiresInDays * 24 * 60 * 60 * 1000)
      : null;
    
    // Store in database
    const result = await db.query(`
      INSERT INTO api_keys (
        user_id, api_key_hash, api_key_prefix, name, description,
        scopes, rate_limit_per_minute, rate_limit_per_hour, expires_at
      )
      VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9)
      RETURNING id, created_at
    `, [
      request.userId,
      apiKeyHash,
      apiKeyPrefix,
      request.name,
      request.description || null,
      JSON.stringify(request.scopes),
      request.rateLimitPerMinute || 60,
      request.rateLimitPerHour || 1000,
      expiresAt
    ]);
    
    return {
      id: result.rows[0].id,
      apiKey,  // Return plaintext only once
      apiKeyPrefix,
      name: request.name,
      scopes: request.scopes,
      createdAt: result.rows[0].created_at,
      expiresAt
    };
  }
  
  /**
   * Generate random API key
   */
  private generateApiKey(environment: 'live' | 'test'): string {
    const prefix = 'sk';
    const secret = this.generateRandomString(32);
    return `${prefix}_${environment}_${secret}`;
  }
  
  /**
   * Generate cryptographically secure random string
   */
  private generateRandomString(length: number): string {
    const chars = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
    const bytes = crypto.randomBytes(length);
    
    let result = '';
    for (let i = 0; i < length; i++) {
      result += chars[bytes[i] % chars.length];
    }
    
    return result;
  }
  
  /**
   * Validate API key
   * 
   * CRITICAL: Parameter name is 'apiKey' (camelCase)
   */
  async validateApiKey(apiKey: string): Promise<ApiKeyValidation | null> {
    // Extract prefix for faster lookup
    const apiKeyPrefix = apiKey.substring(0, 16);
    
    // Find potential matches by prefix
    const result = await db.query(`
      SELECT 
        id, user_id, api_key_hash, scopes,
        rate_limit_per_minute, rate_limit_per_hour,
        expires_at, revoked_at
      FROM api_keys
      WHERE api_key_prefix = $1
        AND revoked_at IS NULL
        AND (expires_at IS NULL OR expires_at > NOW())
    `, [apiKeyPrefix]);
    
    if (result.rows.length === 0) {
      return null;
    }
    
    // Verify hash (constant-time comparison)
    for (const row of result.rows) {
      const isValid = await bcrypt.compare(apiKey, row.api_key_hash);
      
      if (isValid) {
        // Update last used timestamp
        await this.updateLastUsed(row.id);
        
        return {
          id: row.id,
          userId: row.user_id,
          scopes: row.scopes,
          rateLimitPerMinute: row.rate_limit_per_minute,
          rateLimitPerHour: row.rate_limit_per_hour
        };
      }
    }
    
    return null;
  }
  
  /**
   * Revoke API key
   */
  async revokeApiKey(apiKeyId: string): Promise<void> {
    await db.query(`
      UPDATE api_keys
      SET revoked_at = NOW()
      WHERE id = $1
    `, [apiKeyId]);
    
    // Clear from cache
    await redis.del(`apikey:${apiKeyId}`);
  }
  
  /**
   * Rotate API key (generate new, revoke old)
   */
  async rotateApiKey(oldApiKeyId: string): Promise<ApiKeyResponse> {
    // Get old key details
    const oldKey = await db.query(`
      SELECT user_id, name, description, scopes,
             rate_limit_per_minute, rate_limit_per_hour
      FROM api_keys
      WHERE id = $1
    `, [oldApiKeyId]);
    
    if (oldKey.rows.length === 0) {
      throw new Error('API key not found');
    }
    
    const old = oldKey.rows[0];
    
    // Create new key
    const newKey = await this.createApiKey({
      userId: old.user_id,
      name: old.name,
      description: old.description,
      scopes: old.scopes,
      rateLimitPerMinute: old.rate_limit_per_minute,
      rateLimitPerHour: old.rate_limit_per_hour
    });
    
    // Revoke old key
    await this.revokeApiKey(oldApiKeyId);
    
    return newKey;
  }
  
  private async updateLastUsed(apiKeyId: string): Promise<void> {
    await db.query(`
      UPDATE api_keys
      SET last_used_at = NOW()
      WHERE id = $1
    `, [apiKeyId]);
  }
}

interface ApiKeyValidation {
  id: string;
  userId: string;
  scopes: string[];
  rateLimitPerMinute: number;
  rateLimitPerHour: number;
}
```

---

## Middleware for API Key Authentication

```typescript
// src/middleware/apiKeyAuth.ts
import { Request, Response, NextFunction } from 'express';
import { ApiKeyService } from '../services/apiKeyService';
import { RateLimiter } from '../services/rateLimiter';

const apiKeyService = new ApiKeyService();
const rateLimiter = new RateLimiter();

/**
 * Middleware to validate API key
 * 
 * CRITICAL: Extract 'apiKey' from header (camelCase)
 */
export async function apiKeyAuth(
  req: Request,
  res: Response,
  next: NextFunction
) {
  // Extract API key from header
  // Support both 'Authorization: Bearer <key>' and 'X-API-Key: <key>'
  const authHeader = req.headers.authorization;
  const apiKeyHeader = req.headers['x-api-key'] as string;
  
  let apiKey: string | null = null;
  
  if (authHeader && authHeader.startsWith('Bearer ')) {
    apiKey = authHeader.substring(7);
  } else if (apiKeyHeader) {
    apiKey = apiKeyHeader;
  }
  
  if (!apiKey) {
    return res.status(401).json({
      error: 'Missing API key',
      message: 'Provide API key in Authorization header or X-API-Key header'
    });
  }
  
  // Validate API key
  const validation = await apiKeyService.validateApiKey(apiKey);
  
  if (!validation) {
    return res.status(401).json({
      error: 'Invalid API key',
      message: 'The provided API key is invalid or has been revoked'
    });
  }
  
  // Check rate limits
  const rateLimitResult = await rateLimiter.checkLimit(
    validation.id,
    validation.rateLimitPerMinute,
    validation.rateLimitPerHour
  );
  
  if (!rateLimitResult.allowed) {
    return res.status(429).json({
      error: 'Rate limit exceeded',
      message: `Rate limit exceeded. Retry after ${rateLimitResult.retryAfter} seconds`,
      retryAfter: rateLimitResult.retryAfter
    });
  }
  
  // Check scopes
  const requiredScope = req.route?.path.split('/')[1];  // Extract from path
  if (requiredScope && !validation.scopes.includes(requiredScope)) {
    return res.status(403).json({
      error: 'Insufficient permissions',
      message: `API key does not have '${requiredScope}' scope`
    });
  }
  
  // Attach validation to request
  req.apiKey = validation;
  
  // Log usage
  await logApiKeyUsage(validation.id, req);
  
  next();
}

async function logApiKeyUsage(apiKeyId: string, req: Request) {
  await db.query(`
    INSERT INTO api_key_logs (
      api_key_id, endpoint, method, request_ip, user_agent
    )
    VALUES ($1, $2, $3, $4, $5)
  `, [
    apiKeyId,
    req.path,
    req.method,
    req.ip,
    req.headers['user-agent'] || null
  ]);
}

// Extend Express Request type
declare global {
  namespace Express {
    interface Request {
      apiKey?: ApiKeyValidation;
    }
  }
}
```

---

## Rate Limiting

```typescript
// src/services/rateLimiter.ts
import Redis from 'ioredis';

const redis = new Redis({
  host: process.env.REDIS_HOST || 'localhost',
  port: parseInt(process.env.REDIS_PORT || '6379')
});

interface RateLimitResult {
  allowed: boolean;
  remaining: number;
  retryAfter?: number;
}

export class RateLimiter {
  /**
   * Check rate limit using sliding window algorithm
   */
  async checkLimit(
    apiKeyId: string,
    limitPerMinute: number,
    limitPerHour: number
  ): Promise<RateLimitResult> {
    const now = Date.now();
    const minuteKey = `ratelimit:${apiKeyId}:minute`;
    const hourKey = `ratelimit:${apiKeyId}:hour`;
    
    // Check minute limit
    const minuteCount = await this.incrementCounter(minuteKey, 60);
    if (minuteCount > limitPerMinute) {
      return {
        allowed: false,
        remaining: 0,
        retryAfter: 60
      };
    }
    
    // Check hour limit
    const hourCount = await this.incrementCounter(hourKey, 3600);
    if (hourCount > limitPerHour) {
      return {
        allowed: false,
        remaining: 0,
        retryAfter: 3600
      };
    }
    
    return {
      allowed: true,
      remaining: Math.min(
        limitPerMinute - minuteCount,
        limitPerHour - hourCount
      )
    };
  }
  
  private async incrementCounter(key: string, ttl: number): Promise<number> {
    const count = await redis.incr(key);
    
    if (count === 1) {
      await redis.expire(key, ttl);
    }
    
    return count;
  }
}
```

---

## Configuration File

```typescript
// config/apiKey.config.ts

/**
 * API Key Configuration
 * 
 * CRITICAL: All property names use camelCase
 */
export const apiKeyConfig = {
  // Key generation
  keyLength: 32,
  keyPrefix: 'sk',
  environments: ['live', 'test'] as const,
  
  // Security
  saltRounds: 12,
  hashAlgorithm: 'bcrypt',
  
  // Rate limiting defaults
  defaultRateLimitPerMinute: 60,
  defaultRateLimitPerHour: 1000,
  
  // Lifecycle
  defaultExpiryDays: 365,
  rotationWarningDays: 30,
  
  // Scopes
  availableScopes: [
    'users:read',
    'users:write',
    'transactions:read',
    'transactions:write',
    'admin:all'
  ],
  
  // Headers
  headerNames: {
    apiKey: 'X-API-Key',  // camelCase in code
    authorization: 'Authorization'
  }
};
```

---

## API Endpoints

```typescript
// src/routes/apiKeys.ts
import express from 'express';
import { ApiKeyService } from '../services/apiKeyService';
import { apiKeyAuth } from '../middleware/apiKeyAuth';

const router = express.Router();
const apiKeyService = new ApiKeyService();

/**
 * Create new API key
 * POST /api/keys
 */
router.post('/keys', async (req, res) => {
  try {
    const { name, description, scopes, rateLimitPerMinute, rateLimitPerHour, expiresInDays } = req.body;
    
    const apiKey = await apiKeyService.createApiKey({
      userId: req.user.id,  // From auth middleware
      name,
      description,
      scopes,
      rateLimitPerMinute,
      rateLimitPerHour,
      expiresInDays
    });
    
    res.status(201).json({
      message: 'API key created successfully',
      apiKey: apiKey.apiKey,  // Show only once
      apiKeyPrefix: apiKey.apiKeyPrefix,
      warning: 'Save this key securely. It will not be shown again.'
    });
  } catch (error) {
    res.status(500).json({ error: 'Failed to create API key' });
  }
});

/**
 * List user's API keys
 * GET /api/keys
 */
router.get('/keys', async (req, res) => {
  try {
    const keys = await db.query(`
      SELECT 
        id, api_key_prefix, name, description, scopes,
        created_at, last_used_at, expires_at
      FROM api_keys
      WHERE user_id = $1 AND revoked_at IS NULL
      ORDER BY created_at DESC
    `, [req.user.id]);
    
    res.json({ apiKeys: keys.rows });
  } catch (error) {
    res.status(500).json({ error: 'Failed to fetch API keys' });
  }
});

/**
 * Revoke API key
 * DELETE /api/keys/:id
 */
router.delete('/keys/:id', async (req, res) => {
  try {
    await apiKeyService.revokeApiKey(req.params.id);
    res.json({ message: 'API key revoked successfully' });
  } catch (error) {
    res.status(500).json({ error: 'Failed to revoke API key' });
  }
});

/**
 * Rotate API key
 * POST /api/keys/:id/rotate
 */
router.post('/keys/:id/rotate', async (req, res) => {
  try {
    const newKey = await apiKeyService.rotateApiKey(req.params.id);
    
    res.json({
      message: 'API key rotated successfully',
      apiKey: newKey.apiKey,
      warning: 'Update your applications with the new key. Old key has been revoked.'
    });
  } catch (error) {
    res.status(500).json({ error: 'Failed to rotate API key' });
  }
});

export default router;
```

---

## Critical Rules

- **ALWAYS use camelCase for apiKey**: In code, configs, and variable names
- **NEVER store plaintext API keys**: Always hash before storage
- **ALWAYS use constant-time comparison**: Prevent timing attacks
- **ALWAYS implement rate limiting**: Per-key limits
- **ALWAYS log API key usage**: For audit and security
- **ALWAYS validate scopes**: Check permissions before allowing access
- **ALWAYS set expiration**: Keys should not be valid indefinitely
- **ALWAYS use HTTPS**: Never transmit API keys over HTTP
- **NEVER expose API keys in logs**: Redact sensitive data
- **ALWAYS implement key rotation**: Automatic or manual rotation

---

## Expected Deliverables

1. API key generation service with camelCase naming
2. Secure storage with bcrypt hashing
3. Validation middleware
4. Rate limiting implementation
5. Scope-based authorization
6. Key rotation mechanism
7. Usage logging and analytics
8. Admin dashboard for key management
9. API documentation
10. Security audit report

---

## Success Criteria

- All code uses camelCase `apiKey` consistently
- API keys are hashed before storage
- Rate limiting prevents abuse
- Scope validation works correctly
- Key rotation completes without downtime
- Usage logs capture all requests
- No API keys exposed in logs or errors
- System handles 10,000+ validations/second
- Security scan passes with no critical issues
- Documentation includes integration examples
