# Project Scaffold Specification Document

> A generative specification for bootstrapping full-stack mobile + web applications with identical architecture, patterns, and conventions.

## Table of Contents

1. [Overview & Architecture Decisions](#1-overview--architecture-decisions)
2. [Zod Schema Patterns (Backend)](#2-zod-schema-patterns-backend)
3. [Node.js/Express Backend](#3-nodejsexpress-backend)
4. [Next.js/React Frontend](#4-nextjsreact-frontend)
5. [Flutter Mobile Application](#5-flutter-mobile-application)
6. [Monorepo Configuration](#6-monorepo-configuration)
7. [Shared Configurations](#7-shared-configurations)
8. [Quick Start Guide](#8-quick-start-guide)
9. [Appendix](#appendix)

---

## 1. Overview & Architecture Decisions

### 1.1 Tech Stack Summary

| Layer | Technology | Key Libraries |
|-------|------------|---------------|
| **Backend** | Node.js 18+ (ES Modules) | Express.js, MongoDB Native Driver, Zod, Firebase Admin SDK, Bull (Redis queues), Pino |
| **Mobile** | Flutter (Dart 3.x) | Provider, Dio, Firebase, Sentry |
| **Web Frontend** | Next.js 16+ (App Router) | React 19, Tailwind CSS, Framer Motion |

### 1.2 Architecture Pattern Rationale

#### Backend: Domain-Driven Design (DDD) with Layered Architecture
```
backend/src/
├── domains/           # Bounded contexts (auth, library, commerce, etc.)
│   └── {domain}/
│       ├── controllers/   # HTTP handlers (thin layer)
│       ├── services/      # Business logic
│       ├── routes/        # Route definitions with validation
│       └── schemas/       # Zod validation schemas
├── infrastructure/    # Cross-cutting technical concerns
│   ├── database/      # MongoDB connection & utilities
│   ├── cache/         # Redis caching layer
│   ├── logging/       # Pino structured logging
│   └── queue/         # Bull job queue
├── middleware/        # Express middleware (auth, error handling)
├── shared/            # Shared utilities across domains
│   ├── middlewares/   # Validation middleware
│   └── utils/         # Response helpers, AppError
└── server.js          # Application entry point
```

**Rationale:**
- **Domains as bounded contexts**: Each domain encapsulates related functionality
- **Service layer for business logic**: Controllers remain thin, services handle complexity
- **Infrastructure separation**: Technical concerns isolated from business logic
- **No ORM**: Direct MongoDB driver for performance and flexibility

#### Mobile: Feature-First with Provider Pattern
```
mobile/lib/
├── config/        # Environment configuration
├── models/        # Data models (fromJson/toJson)
├── navigation/    # Centralized routing
├── providers/     # State management (ChangeNotifier)
├── screens/       # UI screens (one file per screen)
├── services/      # API services & external integrations
├── theme/         # Design system tokens
├── utils/         # Helper utilities
└── widgets/       # Reusable UI components
```

**Rationale:**
- **Provider for state**: Simple, Flutter-native, good for medium complexity
- **Services layer**: Separates API logic from UI
- **Centralized theme**: Consistent design system across app

#### Web Frontend: App Router with Component-First
```
frontend/
├── app/           # Next.js App Router pages
├── components/    # Reusable React components
└── lib/           # Utilities (cn function, etc.)
```

**Rationale:**
- **App Router**: Server components, better performance
- **Tailwind CSS**: Rapid styling with design tokens
- **Minimal state**: Server components reduce client-side complexity

### 1.3 Cross-Cutting Concerns Strategy

| Concern | Backend | Mobile | Web Frontend |
|---------|---------|--------|--------------|
| **Authentication** | Firebase Admin SDK | Firebase Auth | N/A (public pages) |
| **Error Tracking** | Pino + custom handler | Sentry Flutter | N/A |
| **Caching** | Redis | SharedPreferences | Next.js cache |
| **Validation** | Zod schemas | Client-side + API | N/A |
| **Logging** | Pino (structured JSON) | DebugLogger utility | Console |

### 1.4 Type Safety Strategy

```
┌─────────────────────────────────────────────────────────────────┐
│                      TYPE SAFETY FLOW                           │
├─────────────────────────────────────────────────────────────────┤
│  Backend (Zod Schemas)                                          │
│      ↓                                                          │
│  Request Validation → Service Layer → Database                  │
│      ↓                                                          │
│  Response Formatting (formatUserResponse, etc.)                 │
│      ↓                                                          │
│  Mobile (Dart Models)                                           │
│      ↓                                                          │
│  fromJson() → Provider State → UI                               │
└─────────────────────────────────────────────────────────────────┘
```

- **Backend**: Zod validates all incoming requests at route level
- **Mobile**: Dart models with `fromJson()` parse API responses
- **Contract**: Implicit via consistent field naming and response format

---

## 2. Zod Schema Patterns (Backend)

### 2.1 Schema Organization

Schemas are co-located with their domain:

```
backend/src/domains/
├── auth/schemas/auth.schema.js
├── library/schemas/book.schema.js
├── commerce/schemas/commerce.schema.js
└── platform/schemas/feature-flags.schema.js
```

### 2.2 Base Schema Patterns

#### Phone Number Validation
```javascript
import { z } from 'zod';

// Reusable phone number schema with E.164 format
export const phoneNumberSchema = z.string()
  .min(10, 'Phone number must be at least 10 digits')
  .max(15, 'Phone number must not exceed 15 digits')
  .regex(/^\+[1-9]\d{1,14}$/, 'Phone number must be in E.164 format (e.g., +919876543210)');
```

#### Request Wrapper Pattern
```javascript
// Schema for route validation wraps body/params/query
export const sendOTPSchema = z.object({
  body: z.object({
    phoneNumber: phoneNumberSchema,
  }),
});

// Usage in route:
// router.post('/send-otp', validate(sendOTPSchema), controller.sendOTP);
```

### 2.3 Complete Auth Schema Template

```javascript
// backend/src/domains/auth/schemas/auth.schema.js
import { z } from 'zod';

// Reusable field schemas
const phoneNumberSchema = z.string()
  .min(10, 'Phone number must be at least 10 digits')
  .max(15, 'Phone number must not exceed 15 digits')
  .regex(/^\+[1-9]\d{1,14}$/, 'Invalid phone number format');

const otpSchema = z.string()
  .length(6, 'OTP must be exactly 6 digits')
  .regex(/^\d{6}$/, 'OTP must contain only digits');

const idTokenSchema = z.string()
  .min(100, 'Invalid token format')
  .max(5000, 'Token too long');

const nameSchema = z.string()
  .min(1, 'Name cannot be empty')
  .max(100, 'Name must not exceed 100 characters')
  .optional();

// Request schemas
export const sendOTPSchema = z.object({
  body: z.object({
    phoneNumber: phoneNumberSchema,
  }),
});

export const verifyOTPSchema = z.object({
  body: z.object({
    phoneNumber: phoneNumberSchema,
    otp: otpSchema,
    name: nameSchema,
  }),
});

export const verifyFirebaseOTPSchema = z.object({
  body: z.object({
    idToken: idTokenSchema,
    name: nameSchema,
  }),
});

export const verifyGoogleSignInSchema = z.object({
  body: z.object({
    idToken: idTokenSchema,
    name: nameSchema,
    email: z.string().email().optional(),
    profilePicture: z.string().url().optional(),
  }),
});

export const verifyAppleSignInSchema = z.object({
  body: z.object({
    idToken: idTokenSchema,
    name: nameSchema,
    email: z.string().email().optional(),
  }),
});

export const updateProfileSchema = z.object({
  body: z.object({
    name: z.string().min(1).max(100).optional(),
    profilePicture: z.string().url().nullable().optional(),
    genres: z.array(z.string()).max(10).optional(),
    gender: z.enum(['male', 'female', 'other', 'prefer_not_to_say']).nullable().optional(),
    dateOfBirth: z.string().datetime().nullable().optional(),
    address: z.string().max(500).nullable().optional(),
    country: z.string().length(2).nullable().optional(), // ISO 3166-1 alpha-2
  }),
});
```

### 2.4 Validation Middleware

```javascript
// backend/src/shared/middlewares/validate.js
import AppError from '../utils/AppError.js';

const validate = (schema) => (req, res, next) => {
  const result = schema.safeParse({
    body: req.body,
    query: req.query,
    params: req.params,
  });

  if (!result.success) {
    const errors = result.error.issues.map((issue) => ({
      field: issue.path.join('.'),
      message: issue.message,
    }));

    return next(new AppError('Validation failed', 400, errors));
  }

  // Replace with parsed/transformed values
  if (result.data.body) req.body = result.data.body;
  if (result.data.query) req.query = result.data.query;
  if (result.data.params) req.params = result.data.params;

  next();
};

export default validate;
```

### 2.5 Error Schema Template

```javascript
// backend/src/shared/schemas/errors.schema.js
import { z } from 'zod';

export const errorResponseSchema = z.object({
  success: z.literal(false),
  error: z.object({
    type: z.enum([
      'ValidationError',
      'AuthenticationError',
      'AuthorizationError',
      'NotFoundError',
      'ConflictError',
      'RateLimitError',
      'ExternalServiceError',
      'DatabaseError',
      'InternalError',
    ]),
    message: z.string(),
    validationErrors: z.array(z.object({
      field: z.string(),
      message: z.string(),
    })).optional(),
  }),
});

export const successResponseSchema = z.object({
  success: z.literal(true),
  message: z.string(),
  data: z.unknown().optional(),
  meta: z.object({
    page: z.number().optional(),
    limit: z.number().optional(),
    total: z.number().optional(),
  }).optional(),
});
```

### 2.6 Pagination Schema Template

```javascript
// backend/src/shared/schemas/pagination.schema.js
import { z } from 'zod';

export const paginationQuerySchema = z.object({
  page: z.string().transform(Number).pipe(z.number().min(1)).default('1'),
  limit: z.string().transform(Number).pipe(z.number().min(1).max(100)).default('20'),
  sort: z.string().optional(),
  order: z.enum(['asc', 'desc']).optional().default('desc'),
});

export const paginatedResponseSchema = z.object({
  items: z.array(z.unknown()),
  meta: z.object({
    page: z.number(),
    limit: z.number(),
    total: z.number(),
    totalPages: z.number(),
    hasNextPage: z.boolean(),
    hasPreviousPage: z.boolean(),
  }),
});
```

---

## 3. Node.js/Express Backend

### 3.1 Project Structure

```
backend/
├── src/
│   ├── domains/
│   │   ├── auth/
│   │   │   ├── controllers/authController.js
│   │   │   ├── services/authService.js
│   │   │   ├── routes/authRoutes.js
│   │   │   ├── schemas/auth.schema.js
│   │   │   └── routes.js          # Domain route aggregator
│   │   ├── library/
│   │   ├── commerce/
│   │   ├── discovery/
│   │   ├── platform/
│   │   └── sharing/
│   ├── infrastructure/
│   │   ├── database/
│   │   │   └── database.js        # MongoDB connection
│   │   ├── cache/
│   │   │   ├── redis.js           # Redis client
│   │   │   └── redisCacheService.js
│   │   ├── logging/
│   │   │   └── logger.js          # Pino logger
│   │   ├── queue/
│   │   │   └── queueService.js    # Bull job queues
│   │   └── external/
│   │       └── firebase/firebase.js
│   ├── middleware/
│   │   ├── auth.js                # JWT/Firebase verification
│   │   └── errorHandler.js        # Global error handling
│   ├── shared/
│   │   ├── middlewares/
│   │   │   └── validate.js        # Zod validation
│   │   └── utils/
│   │       ├── AppError.js        # Custom error class
│   │       └── response.js        # Response helper
│   └── server.js                  # Application entry
├── .env
└── package.json
```

### 3.2 Package.json Template

```json
{
  "name": "app-backend",
  "version": "1.0.0",
  "type": "module",
  "engines": {
    "node": ">=18.0.0"
  },
  "scripts": {
    "dev": "nodemon src/server.js",
    "start": "node src/server.js",
    "test": "vitest",
    "lint": "eslint src/",
    "format": "prettier --write src/"
  },
  "dependencies": {
    "express": "^4.21.0",
    "mongodb": "^6.8.0",
    "zod": "^3.23.8",
    "firebase-admin": "^12.4.0",
    "pino": "^9.3.2",
    "pino-pretty": "^11.2.2",
    "bull": "^4.16.0",
    "ioredis": "^5.4.1",
    "cors": "^2.8.5",
    "helmet": "^7.1.0",
    "compression": "^1.7.4",
    "express-rate-limit": "^7.4.0",
    "dotenv": "^16.4.5"
  },
  "devDependencies": {
    "nodemon": "^3.1.4",
    "vitest": "^2.0.5",
    "eslint": "^9.9.1",
    "prettier": "^3.3.3"
  }
}
```

### 3.3 Server Entry Point Template

```javascript
// backend/src/server.js
import express from 'express';
import cors from 'cors';
import helmet from 'helmet';
import compression from 'compression';
import rateLimit from 'express-rate-limit';
import dotenv from 'dotenv';

import { connectDB } from './infrastructure/database/database.js';
import logger from './infrastructure/logging/logger.js';
import { errorHandler, notFoundHandler } from './middleware/errorHandler.js';

// Domain routes
import authRoutes from './domains/auth/routes.js';
import libraryRoutes from './domains/library/routes.js';
import platformRoutes from './domains/platform/routes.js';

dotenv.config();

const app = express();
const PORT = process.env.PORT || 3000;

// Security middleware
app.use(helmet());
app.use(cors({
  origin: process.env.FRONTEND_URL || '*',
  credentials: true,
}));

// Rate limiting
app.use(rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100,
  message: { error: 'Too many requests, please try again later.' },
}));

// Body parsing
app.use(compression());
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true }));

// Request logging
app.use((req, res, next) => {
  logger.info({ method: req.method, path: req.path }, 'incoming request');
  next();
});

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'healthy', timestamp: new Date().toISOString() });
});

// API routes
app.use('/api/auth', authRoutes);
app.use('/api/library', libraryRoutes);
app.use('/api/platform', platformRoutes);

// Error handling
app.use(notFoundHandler);
app.use(errorHandler);

// Start server
async function startServer() {
  try {
    await connectDB();
    logger.info('Database connected');

    app.listen(PORT, () => {
      logger.info({ port: PORT }, 'Server started');
    });
  } catch (error) {
    logger.error(error, 'Failed to start server');
    process.exit(1);
  }
}

startServer();
```

### 3.4 Database Connection Template

```javascript
// backend/src/infrastructure/database/database.js
import { MongoClient } from 'mongodb';
import dotenv from 'dotenv';

dotenv.config();

let client = null;
let db = null;

const MAX_RETRIES = 5;
const RETRY_DELAY = 5000;

export async function connectDB(retries = MAX_RETRIES) {
  if (db) return db;

  const uri = process.env.MONGODB_URI;
  if (!uri) {
    throw new Error('MONGODB_URI environment variable is required');
  }

  try {
    client = new MongoClient(uri, {
      maxPoolSize: 50,
      minPoolSize: 5,
      maxIdleTimeMS: 30000,
      connectTimeoutMS: 10000,
      serverSelectionTimeoutMS: 10000,
    });

    await client.connect();
    db = client.db();

    // Create indexes
    await createIndexes(db);

    console.log('MongoDB connected successfully');
    return db;
  } catch (error) {
    console.error(`MongoDB connection failed (attempt ${MAX_RETRIES - retries + 1}):`, error.message);

    if (retries > 0) {
      console.log(`Retrying in ${RETRY_DELAY / 1000} seconds...`);
      await new Promise(resolve => setTimeout(resolve, RETRY_DELAY));
      return connectDB(retries - 1);
    }

    throw error;
  }
}

export function getDB() {
  if (!db) {
    throw new Error('Database not connected. Call connectDB() first.');
  }
  return db;
}

export async function closeDB() {
  if (client) {
    await client.close();
    client = null;
    db = null;
    console.log('MongoDB connection closed');
  }
}

async function createIndexes(db) {
  // Users collection indexes
  await db.collection('users').createIndexes([
    { key: { firebaseUid: 1 }, unique: true },
    { key: { email: 1 }, sparse: true },
    { key: { phoneNumber: 1 }, sparse: true },
  ]);

  // Books collection indexes
  await db.collection('books').createIndexes([
    { key: { userId: 1 } },
    { key: { isbn: 1 } },
    { key: { status: 1 } },
    { key: { createdAt: -1 } },
  ]);

  console.log('Database indexes created');
}
```

### 3.5 Logger Template (Pino)

```javascript
// backend/src/infrastructure/logging/logger.js
import pino from 'pino';

const isProduction = process.env.NODE_ENV === 'production';

const logger = pino({
  level: process.env.LOG_LEVEL || (isProduction ? 'info' : 'debug'),

  transport: isProduction
    ? undefined
    : {
        target: 'pino-pretty',
        options: {
          colorize: true,
          translateTime: 'HH:MM:ss',
          ignore: 'pid,hostname',
        },
      },

  base: {
    service: 'app-backend',
    env: process.env.NODE_ENV || 'development',
  },

  redact: {
    paths: [
      'req.headers.authorization',
      'req.headers.cookie',
      'password',
      'token',
      'accessToken',
      'refreshToken',
    ],
    censor: '[REDACTED]',
  },
});

export default logger;

export const log = {
  debug: (msg, data = {}) => logger.debug(data, msg),
  info: (msg, data = {}) => logger.info(data, msg),
  warn: (msg, data = {}) => logger.warn(data, msg),
  error: (msg, data = {}) => logger.error(data, msg),
};
```

### 3.6 Error Handler Template

```javascript
// backend/src/middleware/errorHandler.js

export const ErrorTypes = {
  VALIDATION: 'ValidationError',
  AUTHENTICATION: 'AuthenticationError',
  AUTHORIZATION: 'AuthorizationError',
  NOT_FOUND: 'NotFoundError',
  CONFLICT: 'ConflictError',
  RATE_LIMIT: 'RateLimitError',
  EXTERNAL_SERVICE: 'ExternalServiceError',
  DATABASE: 'DatabaseError',
  INTERNAL: 'InternalError',
};

export class AppError extends Error {
  constructor(message, statusCode = 500, type = ErrorTypes.INTERNAL, details = null) {
    super(message);
    this.name = 'AppError';
    this.statusCode = statusCode;
    this.type = type;
    this.details = details;
    this.isOperational = true;
    Error.captureStackTrace(this, this.constructor);
  }
}

// Error helper factories
export const validationError = (message, details = null) =>
  new AppError(message, 400, ErrorTypes.VALIDATION, details);

export const notFoundError = (resource = 'Resource') =>
  new AppError(`${resource} not found`, 404, ErrorTypes.NOT_FOUND);

export const authenticationError = (message = 'Authentication required') =>
  new AppError(message, 401, ErrorTypes.AUTHENTICATION);

export const authorizationError = (message = 'Access denied') =>
  new AppError(message, 403, ErrorTypes.AUTHORIZATION);

// User-friendly message mapping
const friendlyMessages = {
  [ErrorTypes.VALIDATION]: 'Please check your input and try again.',
  [ErrorTypes.AUTHENTICATION]: 'Please sign in to continue.',
  [ErrorTypes.AUTHORIZATION]: "You don't have permission to perform this action.",
  [ErrorTypes.NOT_FOUND]: 'The requested resource could not be found.',
  [ErrorTypes.RATE_LIMIT]: 'Too many requests. Please try again later.',
  [ErrorTypes.INTERNAL]: 'An unexpected error occurred. Please try again.',
};

export function errorHandler(error, req, res, next) {
  const isDevelopment = process.env.NODE_ENV === 'development';

  // Convert to AppError if not already
  if (!(error instanceof AppError)) {
    error = new AppError(
      isDevelopment ? error.message : 'An unexpected error occurred',
      error.statusCode || 500,
      ErrorTypes.INTERNAL
    );
  }

  // Log the error
  console.error(`[${error.type}]`, error.message, {
    path: req.path,
    method: req.method,
    userId: req.user?.id,
  });

  // Send response
  res.status(error.statusCode).json({
    success: false,
    error: {
      type: error.type,
      message: friendlyMessages[error.type] || friendlyMessages[ErrorTypes.INTERNAL],
      ...(isDevelopment && { technicalMessage: error.message }),
      ...(error.type === ErrorTypes.VALIDATION && error.details && {
        validationErrors: error.details,
      }),
    },
  });
}

export function notFoundHandler(req, res, next) {
  next(notFoundError(`Route ${req.method} ${req.path}`));
}

export function asyncHandler(fn) {
  return (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next);
  };
}
```

### 3.7 Authentication Middleware Template

```javascript
// backend/src/middleware/auth.js
import { verifyFirebaseToken } from '../infrastructure/external/firebase/firebase.js';
import { getDB } from '../infrastructure/database/database.js';
import { authenticationError } from './errorHandler.js';

export async function authenticate(req, res, next) {
  try {
    const authHeader = req.headers.authorization;

    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      throw authenticationError('No token provided');
    }

    const token = authHeader.split(' ')[1];
    const decodedToken = await verifyFirebaseToken(token);

    // Get user from database
    const db = getDB();
    const user = await db.collection('users').findOne({
      firebaseUid: decodedToken.uid,
    });

    if (!user) {
      throw authenticationError('User not found');
    }

    // Attach user to request
    req.user = {
      id: user._id.toString(),
      firebaseUid: user.firebaseUid,
      email: user.email,
      phoneNumber: user.phoneNumber,
      role: user.role || 'user',
    };

    next();
  } catch (error) {
    next(authenticationError(error.message));
  }
}

// Optional authentication - doesn't fail if no token
export async function optionalAuth(req, res, next) {
  try {
    const authHeader = req.headers.authorization;

    if (authHeader && authHeader.startsWith('Bearer ')) {
      const token = authHeader.split(' ')[1];
      const decodedToken = await verifyFirebaseToken(token);

      const db = getDB();
      const user = await db.collection('users').findOne({
        firebaseUid: decodedToken.uid,
      });

      if (user) {
        req.user = {
          id: user._id.toString(),
          firebaseUid: user.firebaseUid,
          email: user.email,
        };
      }
    }

    next();
  } catch (error) {
    // Continue without authentication
    next();
  }
}
```

### 3.8 Response Helper Template

```javascript
// backend/src/shared/utils/response.js

export const sendResponse = (res, {
  statusCode = 200,
  message = 'Success',
  data = null,
  meta = null,
}) => {
  const response = {
    success: true,
    message,
    ...(data !== null && data !== undefined && { data }),
    ...(meta && { meta }),
  };

  return res.status(statusCode).json(response);
};

export const sendPaginatedResponse = (res, {
  items,
  page,
  limit,
  total,
  message = 'Success',
}) => {
  const totalPages = Math.ceil(total / limit);

  return sendResponse(res, {
    message,
    data: items,
    meta: {
      page,
      limit,
      total,
      totalPages,
      hasNextPage: page < totalPages,
      hasPreviousPage: page > 1,
    },
  });
};
```

### 3.9 Controller Pattern Template

```javascript
// backend/src/domains/{domain}/controllers/{domain}Controller.js
import { sendResponse } from '../../../shared/utils/response.js';
import domainService from '../services/domainService.js';

// Async handler wrapper
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

/**
 * Create resource
 * POST /api/{domain}
 */
export const create = asyncHandler(async (req, res) => {
  const result = await domainService.create(req.body, req.user.id);

  sendResponse(res, {
    statusCode: 201,
    message: 'Created successfully',
    data: result,
  });
});

/**
 * Get all resources
 * GET /api/{domain}
 */
export const getAll = asyncHandler(async (req, res) => {
  const { page, limit, sort, order } = req.query;
  const result = await domainService.getAll(req.user.id, { page, limit, sort, order });

  sendResponse(res, {
    message: 'Retrieved successfully',
    data: result.items,
    meta: result.meta,
  });
});

/**
 * Get single resource
 * GET /api/{domain}/:id
 */
export const getById = asyncHandler(async (req, res) => {
  const result = await domainService.getById(req.params.id, req.user.id);

  sendResponse(res, {
    message: 'Retrieved successfully',
    data: result,
  });
});

/**
 * Update resource
 * PUT /api/{domain}/:id
 */
export const update = asyncHandler(async (req, res) => {
  const result = await domainService.update(req.params.id, req.body, req.user.id);

  sendResponse(res, {
    message: 'Updated successfully',
    data: result,
  });
});

/**
 * Delete resource
 * DELETE /api/{domain}/:id
 */
export const remove = asyncHandler(async (req, res) => {
  await domainService.delete(req.params.id, req.user.id);

  sendResponse(res, {
    message: 'Deleted successfully',
  });
});

export default {
  create,
  getAll,
  getById,
  update,
  remove,
};
```

### 3.10 Service Pattern Template

```javascript
// backend/src/domains/{domain}/services/domainService.js
import { getDB } from '../../../infrastructure/database/database.js';
import { ObjectId } from 'mongodb';
import { notFoundError, authorizationError } from '../../../middleware/errorHandler.js';

class DomainService {
  constructor() {
    this.collectionName = 'items'; // Replace with actual collection
  }

  getCollection() {
    return getDB().collection(this.collectionName);
  }

  async create(data, userId) {
    const collection = this.getCollection();

    const document = {
      ...data,
      userId: new ObjectId(userId),
      createdAt: new Date(),
      updatedAt: new Date(),
    };

    const result = await collection.insertOne(document);

    return {
      id: result.insertedId.toString(),
      ...document,
    };
  }

  async getAll(userId, { page = 1, limit = 20, sort = 'createdAt', order = 'desc' }) {
    const collection = this.getCollection();
    const skip = (page - 1) * limit;

    const [items, total] = await Promise.all([
      collection
        .find({ userId: new ObjectId(userId) })
        .sort({ [sort]: order === 'desc' ? -1 : 1 })
        .skip(skip)
        .limit(limit)
        .toArray(),
      collection.countDocuments({ userId: new ObjectId(userId) }),
    ]);

    return {
      items: items.map(this.formatResponse),
      meta: {
        page,
        limit,
        total,
        totalPages: Math.ceil(total / limit),
        hasNextPage: page < Math.ceil(total / limit),
        hasPreviousPage: page > 1,
      },
    };
  }

  async getById(id, userId) {
    const collection = this.getCollection();

    const item = await collection.findOne({
      _id: new ObjectId(id),
      userId: new ObjectId(userId),
    });

    if (!item) {
      throw notFoundError('Item');
    }

    return this.formatResponse(item);
  }

  async update(id, data, userId) {
    const collection = this.getCollection();

    const result = await collection.findOneAndUpdate(
      { _id: new ObjectId(id), userId: new ObjectId(userId) },
      {
        $set: {
          ...data,
          updatedAt: new Date(),
        },
      },
      { returnDocument: 'after' }
    );

    if (!result) {
      throw notFoundError('Item');
    }

    return this.formatResponse(result);
  }

  async delete(id, userId) {
    const collection = this.getCollection();

    const result = await collection.deleteOne({
      _id: new ObjectId(id),
      userId: new ObjectId(userId),
    });

    if (result.deletedCount === 0) {
      throw notFoundError('Item');
    }

    return { deleted: true };
  }

  formatResponse(doc) {
    return {
      id: doc._id.toString(),
      ...doc,
      _id: undefined,
      userId: doc.userId?.toString(),
    };
  }
}

export default new DomainService();
```

### 3.11 Route Definition Template

```javascript
// backend/src/domains/{domain}/routes/domainRoutes.js
import express from 'express';
import controller from '../controllers/domainController.js';
import validate from '../../../shared/middlewares/validate.js';
import { authenticate } from '../../../middleware/auth.js';
import {
  createSchema,
  updateSchema,
  getByIdSchema,
  listQuerySchema,
} from '../schemas/domain.schema.js';

const router = express.Router();

// All routes require authentication
router.use(authenticate);

// CRUD routes
router.post('/', validate(createSchema), controller.create);
router.get('/', validate(listQuerySchema), controller.getAll);
router.get('/:id', validate(getByIdSchema), controller.getById);
router.put('/:id', validate(updateSchema), controller.update);
router.delete('/:id', validate(getByIdSchema), controller.remove);

export default router;
```

### 3.12 Queue Service Template (Bull)

```javascript
// backend/src/infrastructure/queue/queueService.js
import Queue from 'bull';

class QueueService {
  constructor() {
    this.queues = {};
    this.isInitialized = false;
  }

  async initialize() {
    if (this.isInitialized) return;

    const redisConfig = await this.getRedisConfig();
    if (!redisConfig) {
      console.warn('Queue Service: Redis not available');
      return;
    }

    // Initialize queues with different priorities and retry configs
    this.queues.emails = this.createQueue('emails', {
      defaultJobOptions: {
        attempts: 3,
        backoff: { type: 'exponential', delay: 5000 },
        removeOnComplete: 100,
        removeOnFail: 500,
      },
    });

    this.queues.notifications = this.createQueue('notifications', {
      defaultJobOptions: {
        attempts: 2,
        backoff: { type: 'exponential', delay: 2000 },
        priority: 1, // High priority
        removeOnComplete: 50,
      },
    });

    this.setupEventListeners();
    this.isInitialized = true;
    console.log('Queue Service initialized');
  }

  createQueue(name, options = {}) {
    return new Queue(name, {
      redis: this.redisConfig,
      settings: {
        stalledInterval: 30000,
        maxStalledCount: 3,
        ...options.settings,
      },
      ...options,
    });
  }

  async getRedisConfig() {
    // Return { host, port, password } or null if unavailable
    if (process.env.REDIS_URL) {
      const url = new URL(process.env.REDIS_URL);
      return {
        host: url.hostname,
        port: parseInt(url.port || '6379', 10),
        password: url.password || undefined,
      };
    }
    return null;
  }

  setupEventListeners() {
    Object.entries(this.queues).forEach(([name, queue]) => {
      queue.on('completed', (job, result) => {
        console.log(`Queue [${name}]: Job ${job.id} completed`);
      });

      queue.on('failed', (job, error) => {
        console.error(`Queue [${name}]: Job ${job.id} failed:`, error.message);
      });
    });
  }

  async addJob(queueName, jobName, data, options = {}) {
    const queue = this.queues[queueName];
    if (!queue) throw new Error(`Queue ${queueName} not found`);

    return queue.add(jobName, data, options);
  }

  async closeAll() {
    await Promise.all(
      Object.values(this.queues).map(queue => queue.close())
    );
    this.isInitialized = false;
  }
}

export default new QueueService();
```

---

## 4. Next.js/React Frontend

### 4.1 Project Structure

```
frontend/
├── app/
│   ├── layout.tsx         # Root layout with providers
│   ├── page.tsx           # Homepage
│   ├── globals.css        # Global styles with CSS variables
│   ├── privacy/page.tsx   # Static pages
│   ├── terms/page.tsx
│   └── share/
│       └── [token]/       # Dynamic routes
│           └── page.tsx
├── components/
│   ├── ui/                # Reusable UI primitives
│   ├── theme-provider.tsx # Theme context
│   ├── navbar.tsx
│   ├── footer.tsx
│   └── hero.tsx
├── lib/
│   └── utils.ts           # Utility functions (cn, etc.)
├── public/
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

### 4.2 Package.json Template

```json
{
  "name": "app-frontend",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "next": "^16.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "tailwindcss": "^3.4.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.5.0",
    "clsx": "^2.1.0",
    "tailwind-merge": "^3.0.0",
    "class-variance-authority": "^0.7.0",
    "framer-motion": "^12.0.0",
    "lucide-react": "^0.400.0",
    "next-themes": "^0.4.0"
  },
  "devDependencies": {
    "@types/node": "^24.0.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "typescript": "^5.0.0"
  }
}
```

### 4.3 Root Layout Template

```tsx
// frontend/app/layout.tsx
import type { Metadata } from 'next';
import { Inter } from 'next/font/google';
import './globals.css';
import { ThemeProvider } from '@/components/theme-provider';

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
});

export const metadata: Metadata = {
  title: 'App Name - Tagline',
  description: 'App description for SEO',
  keywords: ['keyword1', 'keyword2'],
  authors: [{ name: 'Your Name' }],
  openGraph: {
    title: 'App Name - Tagline',
    description: 'App description for social sharing',
    type: 'website',
  },
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body className={inter.className}>
        <ThemeProvider
          attribute="class"
          defaultTheme="dark"
          enableSystem
          disableTransitionOnChange
        >
          {children}
        </ThemeProvider>
      </body>
    </html>
  );
}
```

### 4.4 Tailwind Configuration Template

```typescript
// frontend/tailwind.config.ts
import type { Config } from 'tailwindcss';

const config: Config = {
  darkMode: 'class',
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        // Use CSS custom properties for dynamic theming
        background: 'rgb(var(--background))',
        surface: 'rgb(var(--surface))',
        'surface-secondary': 'rgb(var(--surface-secondary))',
        text: 'rgb(var(--text))',
        'text-secondary': 'rgb(var(--text-secondary))',
        'text-tertiary': 'rgb(var(--text-tertiary))',
        primary: {
          DEFAULT: 'rgb(var(--primary))',
          dark: 'rgb(var(--primary-dark))',
          light: 'rgb(var(--primary-light))',
        },
        border: 'rgb(var(--border))',
        divider: 'rgb(var(--divider))',
        status: {
          success: '#4CAF50',
          error: '#F44336',
          warning: '#FF9800',
          info: '#2196F3',
        },
      },
      fontFamily: {
        sans: ['Inter', 'sans-serif'],
      },
      spacing: {
        xs: '0.25rem',
        sm: '0.5rem',
        md: '1rem',
        lg: '1.5rem',
        xl: '2rem',
        '2xl': '3rem',
        '3xl': '4rem',
      },
      borderRadius: {
        sm: '0.25rem',
        md: '0.5rem',
        lg: '0.75rem',
        xl: '1rem',
        full: '100px',
      },
    },
  },
  plugins: [],
};

export default config;
```

### 4.5 CSS Variables Template

```css
/* frontend/app/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    /* Light theme */
    --background: 245 241 237;
    --surface: 255 255 255;
    --surface-secondary: 250 248 245;

    --text: 44 24 16;
    --text-secondary: 93 78 55;
    --text-tertiary: 139 115 85;

    --primary: 139 90 60;
    --primary-dark: 107 68 35;
    --primary-light: 166 124 82;

    --border: 224 213 199;
    --divider: 237 231 223;
  }

  .dark {
    /* Dark theme */
    --background: 23 23 23;
    --surface: 38 38 38;
    --surface-secondary: 46 46 46;

    --text: 245 245 245;
    --text-secondary: 163 163 163;
    --text-tertiary: 115 115 115;

    --primary: 166 124 82;
    --primary-dark: 139 90 60;
    --primary-light: 194 157 118;

    --border: 64 64 64;
    --divider: 51 51 51;
  }
}

@layer base {
  * {
    @apply border-border;
  }

  body {
    @apply bg-background text-text;
  }
}
```

### 4.6 Utility Functions Template

```typescript
// frontend/lib/utils.ts
import { type ClassValue, clsx } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

export function formatDate(date: Date | string): string {
  return new Intl.DateTimeFormat('en-US', {
    month: 'short',
    day: 'numeric',
    year: 'numeric',
  }).format(new Date(date));
}

export function truncate(str: string, length: number): string {
  if (str.length <= length) return str;
  return str.slice(0, length) + '...';
}
```

### 4.7 Theme Provider Template

```tsx
// frontend/components/theme-provider.tsx
'use client';

import * as React from 'react';
import { ThemeProvider as NextThemesProvider } from 'next-themes';

export function ThemeProvider({
  children,
  ...props
}: React.ComponentProps<typeof NextThemesProvider>) {
  return <NextThemesProvider {...props}>{children}</NextThemesProvider>;
}
```

---

## 5. Flutter Mobile Application

### 5.1 Project Structure

```
mobile/lib/
├── config/
│   ├── env_config.dart       # Environment configuration
│   ├── api_config.dart       # API endpoints
│   └── firebase_options.dart # Firebase config (generated)
├── constants/
│   └── app_constants.dart    # App-wide constants
├── models/
│   ├── user.dart
│   └── {model}.dart
├── navigation/
│   └── app_router.dart       # Centralized routing
├── providers/
│   ├── auth_provider.dart    # Authentication state
│   └── {feature}_provider.dart
├── screens/
│   ├── splash_screen.dart
│   ├── onboarding_screen.dart
│   ├── {feature}_screen.dart
│   └── {feature}/
│       ├── controllers/      # Complex screen logic
│       └── widgets/          # Screen-specific widgets
├── services/
│   ├── api_service.dart      # Dio HTTP client
│   ├── auth_service.dart     # Authentication
│   ├── sentry_service.dart   # Error tracking
│   └── {feature}_service.dart
├── theme/
│   ├── app_theme.dart        # ThemeData
│   ├── app_colors.dart       # Color palette
│   └── app_spacing.dart      # Spacing scale
├── utils/
│   ├── debug_logger.dart     # Development logging
│   └── {utility}.dart
├── widgets/
│   └── {shared_widget}.dart  # Reusable components
└── main.dart                 # Application entry
```

### 5.2 Pubspec.yaml Template

```yaml
name: app_name
description: App description
publish_to: 'none'
version: 1.0.0+1

environment:
  sdk: '>=3.2.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter

  # UI & Design
  cupertino_icons: ^1.0.6
  flutter_svg: ^2.0.9
  google_fonts: ^6.1.0

  # Firebase
  firebase_core: ^3.3.0
  firebase_auth: ^5.1.4
  firebase_messaging: ^15.1.4

  # Social Authentication
  google_sign_in: ^6.2.1
  sign_in_with_apple: ^7.0.1

  # Networking
  dio: ^5.4.0
  http: ^1.1.2

  # State Management
  provider: ^6.1.1

  # Local Storage
  shared_preferences: ^2.2.2

  # Camera & Image
  camera: ^0.10.5
  image_picker: ^1.0.7
  image: ^4.0.0

  # Barcode Scanning
  mobile_scanner: ^6.0.2

  # URL & Deep Linking
  url_launcher: ^6.2.3
  app_links: ^6.3.4

  # Utilities
  intl: ^0.19.0
  uuid: ^4.3.3
  cached_network_image: ^3.3.1
  package_info_plus: ^8.0.0

  # Error Tracking
  sentry_flutter: ^8.10.1
  sentry_dio: ^8.10.1

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^3.0.1
  mockito: ^5.4.4
  flutter_launcher_icons: ^0.13.1
  flutter_native_splash: ^2.4.0
  build_runner: ^2.10.3
  json_serializable: ^6.11.1

  integration_test:
    sdk: flutter

flutter:
  uses-material-design: true
  assets:
    - assets/images/
    - assets/icons/

flutter_launcher_icons:
  android: true
  ios: true
  image_path: "assets/icons/app_icon.png"
  adaptive_icon_background: "#F5F1ED"
  adaptive_icon_foreground: "assets/icons/app_icon.png"
  remove_alpha_ios: true

flutter_native_splash:
  image: assets/icons/app_icon.png
  color: "#F5F1ED"
  android: true
  ios: true
  fullscreen: true
```

### 5.3 Main Entry Point Template

```dart
// mobile/lib/main.dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:provider/provider.dart';
import 'package:firebase_core/firebase_core.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'package:sentry_flutter/sentry_flutter.dart';

import 'firebase_options.dart';
import 'config/env_config.dart';
import 'services/auth_service.dart';
import 'services/sentry_service.dart';
import 'providers/auth_provider.dart';
import 'navigation/app_router.dart';
import 'theme/app_theme.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Initialize environment configuration first
  await EnvConfig.initialize();

  // Initialize Sentry for error tracking
  await SentryService.initialize();

  // Set up Flutter error handlers
  FlutterError.onError = (details) {
    FlutterError.presentError(details);
    if (SentryService.isInitialized) {
      Sentry.captureException(details.exception, stackTrace: details.stack);
    }
  };

  // Initialize Firebase
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );

  // Set system UI style
  SystemChrome.setSystemUIOverlayStyle(
    const SystemUiOverlayStyle(
      statusBarColor: Colors.transparent,
      statusBarIconBrightness: Brightness.dark,
    ),
  );

  // Initialize shared preferences
  final prefs = await SharedPreferences.getInstance();

  runApp(MyApp(prefs: prefs));
}

class MyApp extends StatelessWidget {
  final SharedPreferences prefs;

  const MyApp({super.key, required this.prefs});

  @override
  Widget build(BuildContext context) {
    return MultiProvider(
      providers: [
        Provider<SharedPreferences>.value(value: prefs),
        Provider<AuthService>(create: (_) => AuthService()),
        ChangeNotifierProvider<AuthProvider>(
          create: (context) => AuthProvider(
            authService: context.read<AuthService>(),
            prefs: prefs,
          )..checkAuthStatus(),
        ),
      ],
      child: MaterialApp(
        title: 'App Name',
        debugShowCheckedModeBanner: false,
        theme: AppTheme.lightTheme,
        navigatorKey: AppRouter.navigatorKey,
        onGenerateRoute: AppRouter.generateRoute,
        initialRoute: AppRouter.splash,
      ),
    );
  }
}
```

### 5.4 Environment Configuration Template

```dart
// mobile/lib/config/env_config.dart
import 'package:flutter/foundation.dart';

enum Environment { development, staging, production }

class EnvConfig {
  static Environment _currentEnv = Environment.development;
  static late EnvSettings _settings;
  static bool _initialized = false;

  static Future<void> initialize({Environment? environment}) async {
    if (_initialized) return;

    _currentEnv = environment ?? _getEnvironmentFromString(
      const String.fromEnvironment('ENV', defaultValue: 'development')
    );

    _settings = _getSettingsForEnvironment(_currentEnv);
    _initialized = true;

    if (kDebugMode) {
      print('Environment: ${_currentEnv.name}');
      print('API URL: ${_settings.apiBaseUrl}');
    }
  }

  static Environment get currentEnvironment => _currentEnv;
  static bool get isDevelopment => _currentEnv == Environment.development;
  static bool get isProduction => _currentEnv == Environment.production;

  static EnvSettings get settings {
    if (!_initialized) {
      throw StateError('EnvConfig not initialized.');
    }
    return _settings;
  }

  static Environment _getEnvironmentFromString(String env) {
    switch (env.toLowerCase()) {
      case 'production':
      case 'prod':
        return Environment.production;
      case 'staging':
        return Environment.staging;
      default:
        return Environment.development;
    }
  }

  static EnvSettings _getSettingsForEnvironment(Environment env) {
    switch (env) {
      case Environment.development:
        return DevelopmentSettings();
      case Environment.production:
        return ProductionSettings();
      case Environment.staging:
        return StagingSettings();
    }
  }
}

abstract class EnvSettings {
  String get apiBaseUrl;
  Duration get apiTimeout;
  bool get enableAnalytics;
  bool get enableCrashReporting;
  bool get enableDebugLogging;
  String get appName;
  String get sentryDsn;
}

class DevelopmentSettings implements EnvSettings {
  @override
  final String apiBaseUrl = 'http://192.168.1.100:3000/api';
  @override
  final Duration apiTimeout = const Duration(seconds: 30);
  @override
  final bool enableAnalytics = false;
  @override
  final bool enableCrashReporting = false;
  @override
  final bool enableDebugLogging = true;
  @override
  final String appName = 'App (Dev)';
  @override
  final String sentryDsn = '';
}

class ProductionSettings implements EnvSettings {
  @override
  final String apiBaseUrl = 'https://api.example.com/api';
  @override
  final Duration apiTimeout = const Duration(seconds: 30);
  @override
  final bool enableAnalytics = true;
  @override
  final bool enableCrashReporting = true;
  @override
  final bool enableDebugLogging = false;
  @override
  final String appName = 'App';
  @override
  final String sentryDsn = 'YOUR_SENTRY_DSN';
}

class StagingSettings implements EnvSettings {
  @override
  final String apiBaseUrl = 'https://staging-api.example.com/api';
  @override
  final Duration apiTimeout = const Duration(seconds: 30);
  @override
  final bool enableAnalytics = true;
  @override
  final bool enableCrashReporting = true;
  @override
  final bool enableDebugLogging = true;
  @override
  final String appName = 'App (Staging)';
  @override
  final String sentryDsn = 'YOUR_SENTRY_DSN';
}
```

### 5.5 API Service Template (Dio)

```dart
// mobile/lib/services/api_service.dart
import 'package:dio/dio.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'package:sentry_dio/sentry_dio.dart';
import 'package:firebase_auth/firebase_auth.dart' as firebase_auth;
import '../config/api_config.dart';
import '../config/env_config.dart';

/// Helper class for unwrapping API responses
class ApiResponse {
  static dynamic unwrap(dynamic responseData) {
    if (responseData == null) return null;
    if (responseData is Map<String, dynamic> && responseData.containsKey('data')) {
      return responseData['data'] ?? responseData;
    }
    return responseData;
  }

  static Map<String, dynamic> unwrapMap(dynamic responseData) {
    final unwrapped = unwrap(responseData);
    if (unwrapped is Map<String, dynamic>) return unwrapped;
    if (responseData is Map<String, dynamic>) return responseData;
    return {};
  }

  static List<dynamic> unwrapList(dynamic responseData) {
    final unwrapped = unwrap(responseData);
    if (unwrapped is List<dynamic>) return unwrapped;
    return [];
  }
}

class ApiService {
  late final Dio _dio;
  final SharedPreferences? _prefs;
  final firebase_auth.FirebaseAuth _firebaseAuth = firebase_auth.FirebaseAuth.instance;

  ApiService({SharedPreferences? prefs}) : _prefs = prefs {
    _dio = Dio(
      BaseOptions(
        baseUrl: ApiConfig.baseUrl,
        connectTimeout: ApiConfig.timeout,
        receiveTimeout: ApiConfig.timeout,
        headers: {'Content-Type': 'application/json'},
      ),
    );

    // Auth token interceptor
    _dio.interceptors.add(
      InterceptorsWrapper(
        onRequest: (options, handler) async {
          String? token = await _getAuthToken();
          if (token != null) {
            options.headers['Authorization'] = 'Bearer $token';
          }
          return handler.next(options);
        },
        onError: (error, handler) {
          if (error.response?.statusCode == 401) {
            _clearAuthToken();
          }
          return handler.next(error);
        },
      ),
    );

    // Add Sentry integration
    if (EnvConfig.settings.sentryDsn.isNotEmpty) {
      _dio.addSentry();
    }
  }

  Future<String?> _getAuthToken() async {
    final prefs = _prefs ?? await SharedPreferences.getInstance();
    return prefs.getString('authToken');
  }

  Future<void> _clearAuthToken() async {
    final prefs = _prefs ?? await SharedPreferences.getInstance();
    await prefs.remove('authToken');
  }

  Future<Response> get(String path, {Map<String, dynamic>? queryParameters}) =>
      _dio.get(path, queryParameters: queryParameters);

  Future<Response> post(String path, {dynamic data, Map<String, dynamic>? queryParameters}) =>
      _dio.post(path, data: data, queryParameters: queryParameters);

  Future<Response> put(String path, {dynamic data, Map<String, dynamic>? queryParameters}) =>
      _dio.put(path, data: data, queryParameters: queryParameters);

  Future<Response> delete(String path, {Map<String, dynamic>? queryParameters}) =>
      _dio.delete(path, queryParameters: queryParameters);
}
```

### 5.6 Theme Configuration Templates

```dart
// mobile/lib/theme/app_colors.dart
import 'package:flutter/material.dart';

class AppColors {
  // Primary colors
  static const Color primary = Color(0xFF8B5A3C);
  static const Color primaryDark = Color(0xFF6B4423);
  static const Color primaryLight = Color(0xFFA67C52);

  // Background colors
  static const Color background = Color(0xFFF5F1ED);
  static const Color surface = Color(0xFFFFFFFF);
  static const Color surfaceSecondary = Color(0xFFFAF8F5);

  // Text colors
  static const Color text = Color(0xFF2C1810);
  static const Color textSecondary = Color(0xFF5D4E37);
  static const Color textTertiary = Color(0xFF8B7355);

  // Status colors
  static const Color success = Color(0xFF4CAF50);
  static const Color error = Color(0xFFF44336);
  static const Color warning = Color(0xFFFF9800);
  static const Color info = Color(0xFF2196F3);

  // UI elements
  static const Color border = Color(0xFFE0D5C7);
  static const Color divider = Color(0xFFEDE7DF);
}
```

```dart
// mobile/lib/theme/app_spacing.dart
class AppSpacing {
  static const double xs = 4.0;
  static const double sm = 8.0;
  static const double md = 16.0;
  static const double lg = 24.0;
  static const double xl = 32.0;
  static const double xxl = 48.0;

  static const double radiusSm = 4.0;
  static const double radiusMd = 8.0;
  static const double radiusLg = 12.0;
  static const double radiusXl = 16.0;
  static const double radiusRound = 100.0;
}
```

```dart
// mobile/lib/theme/app_theme.dart
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';
import 'app_colors.dart';
import 'app_spacing.dart';

class AppTheme {
  static ThemeData get lightTheme {
    return ThemeData(
      useMaterial3: true,
      colorScheme: const ColorScheme.light(
        primary: AppColors.primary,
        secondary: AppColors.primaryLight,
        surface: AppColors.surface,
        error: AppColors.error,
        onPrimary: AppColors.surface,
        onSurface: AppColors.text,
      ),
      scaffoldBackgroundColor: AppColors.background,
      textTheme: GoogleFonts.interTextTheme(
        const TextTheme(
          displayLarge: TextStyle(fontSize: 32, fontWeight: FontWeight.w700),
          displayMedium: TextStyle(fontSize: 28, fontWeight: FontWeight.w600),
          headlineMedium: TextStyle(fontSize: 20, fontWeight: FontWeight.w600),
          bodyLarge: TextStyle(fontSize: 16, fontWeight: FontWeight.w400),
          bodyMedium: TextStyle(fontSize: 14, fontWeight: FontWeight.w400),
        ),
      ).apply(bodyColor: AppColors.text, displayColor: AppColors.text),
      appBarTheme: AppBarTheme(
        elevation: 0,
        backgroundColor: AppColors.surface,
        foregroundColor: AppColors.text,
        titleTextStyle: GoogleFonts.inter(
          fontSize: 20,
          fontWeight: FontWeight.w600,
          color: AppColors.text,
        ),
      ),
      elevatedButtonTheme: ElevatedButtonThemeData(
        style: ElevatedButton.styleFrom(
          elevation: 0,
          backgroundColor: AppColors.primary,
          foregroundColor: AppColors.surface,
          padding: const EdgeInsets.symmetric(
            horizontal: AppSpacing.lg,
            vertical: AppSpacing.md,
          ),
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(AppSpacing.radiusLg),
          ),
        ),
      ),
      inputDecorationTheme: InputDecorationTheme(
        filled: true,
        fillColor: AppColors.surface,
        border: OutlineInputBorder(
          borderRadius: BorderRadius.circular(AppSpacing.radiusLg),
          borderSide: const BorderSide(color: AppColors.border, width: 2),
        ),
        enabledBorder: OutlineInputBorder(
          borderRadius: BorderRadius.circular(AppSpacing.radiusLg),
          borderSide: const BorderSide(color: AppColors.border, width: 2),
        ),
        focusedBorder: OutlineInputBorder(
          borderRadius: BorderRadius.circular(AppSpacing.radiusLg),
          borderSide: const BorderSide(color: AppColors.primary, width: 2),
        ),
      ),
    );
  }
}
```

### 5.7 Navigation/Router Template

```dart
// mobile/lib/navigation/app_router.dart
import 'package:flutter/material.dart';
import '../screens/splash_screen.dart';
import '../screens/onboarding_screen.dart';
import '../screens/auth_screen.dart';
import '../screens/home_screen.dart';

class AppRouter {
  static final GlobalKey<NavigatorState> navigatorKey = GlobalKey<NavigatorState>();

  static const String splash = '/';
  static const String onboarding = '/onboarding';
  static const String auth = '/auth';
  static const String home = '/home';

  static Route<dynamic> generateRoute(RouteSettings settings) {
    switch (settings.name) {
      case splash:
        return MaterialPageRoute(builder: (_) => const SplashScreen());
      case onboarding:
        return MaterialPageRoute(builder: (_) => const OnboardingScreen());
      case auth:
        final args = settings.arguments as Map<String, dynamic>?;
        return MaterialPageRoute(
          builder: (_) => AuthScreen(
            showGuestOption: args?['showGuestOption'] ?? false,
          ),
        );
      case home:
        return MaterialPageRoute(builder: (_) => const HomeScreen());
      default:
        return MaterialPageRoute(
          builder: (_) => Scaffold(
            body: Center(child: Text('No route defined for ${settings.name}')),
          ),
        );
    }
  }

  static void navigateTo(String routeName, {Object? arguments}) {
    navigatorKey.currentState?.pushNamed(routeName, arguments: arguments);
  }

  static void replaceTo(String routeName, {Object? arguments}) {
    navigatorKey.currentState?.pushReplacementNamed(routeName, arguments: arguments);
  }

  static void navigateAndClearStack(String routeName, {Object? arguments}) {
    navigatorKey.currentState?.pushNamedAndRemoveUntil(
      routeName, (route) => false, arguments: arguments);
  }

  static void pop<T>([T? result]) {
    navigatorKey.currentState?.pop(result);
  }
}
```

### 5.8 Sentry Service Template

```dart
// mobile/lib/services/sentry_service.dart
import 'package:flutter/foundation.dart';
import 'package:sentry_flutter/sentry_flutter.dart';
import '../config/env_config.dart';
import '../models/user.dart';

class SentryService {
  static bool _isInitialized = false;
  static bool get isInitialized => _isInitialized;

  static Future<void> initialize() async {
    final dsn = EnvConfig.settings.sentryDsn;
    if (dsn.isEmpty || !EnvConfig.settings.enableCrashReporting) return;

    await SentryFlutter.init(
      (options) {
        options.dsn = dsn;
        options.environment = EnvConfig.currentEnvironment.name;
        options.tracesSampleRate = 0.2;
        options.enableAutoNativeBreadcrumbs = true;
        options.enableAutoPerformanceTracing = true;
        options.debug = kDebugMode;
        options.beforeSend = _beforeSend;
      },
    );

    _isInitialized = true;
  }

  static SentryEvent? _beforeSend(SentryEvent event, Hint hint) {
    final message = event.throwable?.toString() ?? '';
    // Filter network errors
    if (message.contains('SocketException')) return null;
    return event;
  }

  static void setUser(User user) {
    if (!_isInitialized) return;
    Sentry.configureScope((scope) {
      scope.setUser(SentryUser(id: user.id));
    });
  }

  static void clearUser() {
    if (!_isInitialized) return;
    Sentry.configureScope((scope) => scope.setUser(null));
  }

  static void captureException(dynamic exception, {dynamic stackTrace, String? operation}) {
    if (!_isInitialized) return;
    Sentry.captureException(exception, stackTrace: stackTrace);
  }
}
```

---

## 6. Monorepo Configuration

### 6.1 Root Package.json

```json
{
  "name": "app-monorepo",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "backend": "cd backend && npm run dev",
    "frontend": "cd frontend && npm run dev",
    "mobile:dev": "cd mobile && flutter run --dart-define=ENV=development",
    "mobile:prod": "cd mobile && flutter run --dart-define=ENV=production --release",
    "install:all": "npm install && cd backend && npm install && cd ../frontend && npm install && cd ../mobile && flutter pub get",
    "clean": "rm -rf node_modules && rm -rf backend/node_modules && rm -rf frontend/node_modules"
  }
}
```

### 6.2 Project Structure

```
project-root/
├── backend/               # Node.js/Express backend
│   ├── src/
│   ├── package.json
│   └── .env
├── frontend/              # Next.js web frontend
│   ├── app/
│   ├── components/
│   ├── package.json
│   └── .env.local
├── mobile/                # Flutter mobile app
│   ├── lib/
│   ├── ios/
│   ├── android/
│   └── pubspec.yaml
├── package.json           # Root monorepo config
├── .gitignore
└── README.md
```

---

## 7. Shared Configurations

### 7.1 Environment Variables

#### Backend (.env)
```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/appdb
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
FIREBASE_CLIENT_EMAIL=firebase-adminsdk@your-project.iam.gserviceaccount.com
REDIS_URL=redis://localhost:6379
FRONTEND_URL=http://localhost:3000
```

#### Frontend (.env.local)
```env
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### 7.2 Git Ignore Template

```gitignore
node_modules/
.next/
build/
dist/
.env
.env.local
.DS_Store
*.log
coverage/
mobile/.dart_tool/
mobile/build/
mobile/ios/Pods/
mobile/android/.gradle/
```

---

## 8. Quick Start Guide

### 8.1 Prerequisites

- Node.js 18+
- Flutter SDK 3.2+
- MongoDB (local or Atlas)
- Firebase project

### 8.2 Setup Steps

```bash
# 1. Clone and install
git clone <repo-url>
cd project-root
npm run install:all

# 2. Configure backend
cd backend
cp .env.example .env
# Edit .env with your credentials
npm run dev

# 3. Configure frontend
cd ../frontend
cp .env.example .env.local
npm run dev

# 4. Configure mobile
cd ../mobile
flutter pub get
# Add Firebase config files
flutter run --dart-define=ENV=development
```

---

## Appendix

### A. Response Format Standard

```json
// Success
{
  "success": true,
  "message": "Operation completed",
  "data": { ... },
  "meta": { "page": 1, "limit": 20, "total": 100 }
}

// Error
{
  "success": false,
  "error": {
    "type": "ValidationError",
    "message": "Please check your input.",
    "validationErrors": [{ "field": "email", "message": "Invalid email" }]
  }
}
```

### B. Naming Conventions

| Context | Convention | Example |
|---------|------------|---------|
| JS files | camelCase | `authService.js` |
| Dart files | snake_case | `auth_service.dart` |
| Classes | PascalCase | `AuthService` |
| Functions | camelCase | `getCurrentUser` |
| Constants | UPPER_SNAKE | `MAX_RETRIES` |
| DB collections | snake_case | `user_profiles` |
| API routes | kebab-case | `/api/user-profile` |
