# Design Document: Learnify

## Overview

Learnify is built as a serverless web application on AWS infrastructure, leveraging AI language models to generate human-friendly explanations of code, technical concepts, and error messages. The system follows a three-tier architecture: a React-based frontend, a serverless backend API, and an AI integration layer that communicates with external AI model providers.

### Key Design Principles

- **Serverless-First**: Use AWS Lambda and managed services to minimize operational overhead
- **Cost-Conscious**: Implement caching and rate limiting to control AI API costs
- **Scalable**: Stateless design enables horizontal scaling
- **Secure**: Defense-in-depth with encryption, authentication, and input validation
- **Fast**: Sub-5-second response times through efficient processing and caching

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[User Browser] --> CF[CloudFront CDN]
    CF --> S3[S3 Static Hosting]
    User --> APIG[API Gateway]
    APIG --> Auth[Auth Lambda]
    APIG --> Query[Query Lambda]
    APIG --> History[History Lambda]
    
    Auth --> DDB[(DynamoDB Users)]
    Query --> Cache[(ElastiCache Redis)]
    Query --> AI[AI Integration Service]
    Query --> DDB2[(DynamoDB History)]
    History --> DDB2
    
    AI --> OpenAI[OpenAI API]
    AI --> SQS[SQS Queue]
    
    subgraph "Frontend"
        S3
    end
    
    subgraph "Backend API"
        APIG
        Auth
        Query
        History
    end
    
    subgraph "Data Layer"
        DDB
        DDB2
        Cache
    end
    
    subgraph "AI Layer"
        AI
        SQS
    end
```

### Component Responsibilities

**Frontend (React SPA)**:
- User interface for query submission and explanation display
- Authentication flow and session management
- History browsing and search
- Responsive design for mobile and desktop

**API Gateway**:
- RESTful API endpoint routing
- Request validation and throttling
- CORS configuration
- JWT token validation

**Lambda Functions**:
- **Auth Lambda**: User registration, login, password reset
- **Query Lambda**: Process explanation requests, manage AI calls
- **History Lambda**: Retrieve, search, and delete user history

**DynamoDB Tables**:
- **Users Table**: User accounts, credentials (hashed), metadata
- **History Table**: Query-explanation pairs with timestamps and user associations

**ElastiCache (Redis)**:
- Cache for common queries to reduce AI API costs
- Session storage for active users
- Rate limiting counters

**AI Integration Service**:
- Prompt engineering and context preparation
- API calls to OpenAI GPT-4
- Response parsing and formatting
- Error handling and retry logic

**SQS Queue**:
- Asynchronous processing for non-urgent requests
- Rate limit buffering during high load

## Components and Interfaces

### Frontend Component Structure

```
src/
├── components/
│   ├── Auth/
│   │   ├── Login.tsx
│   │   ├── Register.tsx
│   │   └── PasswordReset.tsx
│   ├── Query/
│   │   ├── QueryInput.tsx
│   │   ├── ExplanationDisplay.tsx
│   │   └── LoadingIndicator.tsx
│   ├── History/
│   │   ├── HistoryList.tsx
│   │   ├── HistorySearch.tsx
│   │   └── HistoryItem.tsx
│   └── Layout/
│       ├── Header.tsx
│       ├── Navigation.tsx
│       └── Footer.tsx
├── services/
│   ├── api.ts
│   ├── auth.ts
│   └── storage.ts
├── hooks/
│   ├── useAuth.ts
│   ├── useQuery.ts
│   └── useHistory.ts
└── utils/
    ├── formatting.ts
    └── validation.ts
```

### Backend API Endpoints

**Authentication Endpoints**:
```
POST /auth/register
  Request: { email: string, password: string }
  Response: { userId: string, token: string }

POST /auth/login
  Request: { email: string, password: string }
  Response: { userId: string, token: string, expiresAt: number }

POST /auth/reset-password
  Request: { email: string }
  Response: { message: string }

POST /auth/confirm-reset
  Request: { token: string, newPassword: string }
  Response: { message: string }
```

**Query Endpoints**:
```
POST /query/explain
  Headers: { Authorization: "Bearer <token>" }
  Request: { 
    query: string,
    type: "code" | "concept" | "error",
    language?: string,
    context?: string
  }
  Response: {
    explanationId: string,
    explanation: string,
    sections: Array<{ title: string, content: string }>,
    generatedAt: number,
    cached: boolean
  }

GET /query/status/{queryId}
  Headers: { Authorization: "Bearer <token>" }
  Response: {
    status: "processing" | "completed" | "failed",
    explanation?: string,
    error?: string
  }
```

**History Endpoints**:
```
GET /history
  Headers: { Authorization: "Bearer <token>" }
  Query: { limit?: number, offset?: number }
  Response: {
    items: Array<{
      id: string,
      query: string,
      explanation: string,
      type: string,
      createdAt: number
    }>,
    total: number
  }

GET /history/search
  Headers: { Authorization: "Bearer <token>" }
  Query: { q: string, limit?: number }
  Response: { items: Array<HistoryItem>, total: number }

DELETE /history/{id}
  Headers: { Authorization: "Bearer <token>" }
  Response: { message: string }
```

### AI Integration Interface

```typescript
interface AIService {
  generateExplanation(request: ExplanationRequest): Promise<ExplanationResponse>
  checkCache(queryHash: string): Promise<CachedExplanation | null>
  saveToCache(queryHash: string, explanation: string, ttl: number): Promise<void>
}

interface ExplanationRequest {
  query: string
  type: "code" | "concept" | "error"
  language?: string
  context?: string
  userId: string
}

interface ExplanationResponse {
  explanation: string
  sections: ExplanationSection[]
  tokensUsed: number
  cached: boolean
}

interface ExplanationSection {
  title: string
  content: string
  codeBlocks?: CodeBlock[]
}

interface CodeBlock {
  language: string
  code: string
}
```

## Data Models

### User Model

```typescript
interface User {
  userId: string              // Primary key (UUID)
  email: string               // Unique, indexed
  passwordHash: string        // bcrypt hash
  createdAt: number          // Unix timestamp
  lastLoginAt: number        // Unix timestamp
  accountStatus: "active" | "suspended" | "deleted"
  metadata: {
    queriesCount: number
    lastQueryAt?: number
  }
}
```

**DynamoDB Schema**:
- Partition Key: `userId`
- GSI: `email-index` (for login lookups)

### History Model

```typescript
interface HistoryEntry {
  historyId: string          // Primary key (UUID)
  userId: string             // Partition key for user queries
  query: string              // Original user query
  queryType: "code" | "concept" | "error"
  language?: string          // Programming language (if applicable)
  context?: string           // Additional context provided
  explanation: string        // Generated explanation
  sections: ExplanationSection[]
  createdAt: number         // Sort key (Unix timestamp)
  tokensUsed: number        // AI tokens consumed
  cached: boolean           // Whether result was cached
}
```

**DynamoDB Schema**:
- Partition Key: `userId`
- Sort Key: `createdAt` (for chronological ordering)
- GSI: `historyId-index` (for direct lookups)

### Cache Model

```typescript
interface CachedQuery {
  queryHash: string          // Redis key (SHA-256 of normalized query)
  explanation: string        // Cached explanation
  sections: ExplanationSection[]
  cachedAt: number          // Unix timestamp
  hitCount: number          // Number of cache hits
  ttl: number               // Time to live in seconds
}
```

**Redis Structure**:
- Key: `query:{queryHash}`
- TTL: 7 days for common queries, 1 day for others
- Eviction: LRU policy

### Session Model

```typescript
interface Session {
  sessionId: string          // JWT token ID
  userId: string
  createdAt: number
  expiresAt: number
  ipAddress: string
  userAgent: string
}
```

**Storage**: Redis with TTL matching JWT expiration

## AI Integration Design

### Prompt Engineering Strategy

The AI Integration Service uses carefully crafted prompts to ensure high-quality, consistent explanations:

**Code Explanation Prompt Template**:
```
You are an expert programming tutor. Explain the following {language} code in a clear, 
human-friendly way. Break down complex logic into understandable steps.

Code:
{code}

Additional Context: {context}

Provide your explanation in the following structure:
1. Overview: What does this code do?
2. Step-by-Step: Break down the logic
3. Key Concepts: Explain important patterns or techniques
4. Common Pitfalls: What could go wrong?
```

**Concept Explanation Prompt Template**:
```
You are an expert technical educator. Explain the concept of "{concept}" in a way 
that builds understanding progressively.

Additional Context: {context}

Structure your explanation as:
1. Simple Definition: Explain in plain language
2. Why It Matters: Real-world relevance
3. How It Works: Technical details with examples
4. Related Concepts: Prerequisites and related topics
```

**Error Explanation Prompt Template**:
```
You are an expert debugger. Analyze this error message and provide actionable guidance.

Error Message:
{error}

Context: {context}

Provide:
1. Error Type: What kind of error is this?
2. Root Cause: Why did this happen?
3. Solution Steps: How to fix it (numbered steps)
4. Prevention: How to avoid this in the future
```

### Caching Strategy

**Cache Key Generation**:
```typescript
function generateCacheKey(request: ExplanationRequest): string {
  const normalized = {
    query: request.query.trim().toLowerCase(),
    type: request.type,
    language: request.language?.toLowerCase() || null,
    // Context is NOT included to maximize cache hits
  }
  return sha256(JSON.stringify(normalized))
}
```

**Cache Decision Logic**:
- Cache all successful explanations
- TTL: 7 days for queries with 3+ hits, 1 day otherwise
- Invalidation: Manual only (no automatic invalidation)
- Size limit: 10,000 entries (LRU eviction)

### Rate Limiting and Cost Control

**User Rate Limits**:
- Free tier: 20 queries per hour
- Authenticated: 100 queries per hour
- Implementation: Redis counters with sliding window

**AI API Cost Management**:
- Maximum tokens per request: 2000 (input + output)
- Timeout: 30 seconds per AI API call
- Retry logic: 3 attempts with exponential backoff
- Fallback: Queue request if rate limit hit

## Error Handling

### Error Categories

**Client Errors (4xx)**:
- `400 Bad Request`: Invalid query format, missing required fields
- `401 Unauthorized`: Missing or invalid JWT token
- `403 Forbidden`: Rate limit exceeded, account suspended
- `404 Not Found`: History item not found
- `413 Payload Too Large`: Query exceeds maximum length (10,000 characters)

**Server Errors (5xx)**:
- `500 Internal Server Error`: Unexpected backend failure
- `502 Bad Gateway`: AI API unavailable
- `503 Service Unavailable`: System overloaded, request queued
- `504 Gateway Timeout`: AI API timeout

### Error Response Format

```typescript
interface ErrorResponse {
  error: {
    code: string              // Machine-readable error code
    message: string           // Human-friendly error message
    details?: any            // Additional error context
    retryAfter?: number      // Seconds until retry allowed (for rate limits)
  }
}
```

### Retry and Fallback Logic

**AI API Failures**:
1. First failure: Retry immediately
2. Second failure: Retry after 2 seconds
3. Third failure: Retry after 5 seconds
4. All retries failed: Return error to user with option to queue request

**Database Failures**:
1. Retry with exponential backoff (max 3 attempts)
2. If history save fails: Log error but return explanation to user
3. If user lookup fails: Return 503 and ask user to retry

## Testing Strategy

### Unit Testing

Unit tests will validate individual components and functions:

**Frontend**:
- Component rendering and user interactions
- Form validation logic
- API service functions
- Utility functions (formatting, validation)

**Backend**:
- Lambda handler functions
- Input validation and sanitization
- Error handling paths
- Cache key generation
- Prompt template rendering

**Focus Areas**:
- Authentication flow edge cases (expired tokens, invalid credentials)
- Query validation (empty queries, oversized queries, special characters)
- Error response formatting
- Cache hit/miss logic

### Property-Based Testing

Property-based tests will verify universal correctness properties across randomized inputs. Each property test will run a minimum of 100 iterations to ensure comprehensive coverage.


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Account Creation Idempotency

*For any* valid email and password combination, creating an account should succeed on the first attempt, and subsequent attempts with the same email should fail with a descriptive error indicating the email is already registered.

**Validates: Requirements 1.1, 1.3**

### Property 2: Authentication Round Trip

*For any* newly created user account, immediately attempting to authenticate with the same credentials should succeed and return a valid session token.

**Validates: Requirements 1.2**

### Property 3: Password Storage Security

*For any* user account in the database, the stored password field should never contain the plaintext password and should be a valid bcrypt hash.

**Validates: Requirements 1.4**

### Property 4: Explanation Generation Completeness

*For any* valid query (code, concept, or error), the generated explanation should contain at least one section with non-empty content and proper structure (title and content fields).

**Validates: Requirements 2.4, 3.2, 4.1, 4.2, 4.4**

### Property 5: Syntax Error Detection

*For any* code snippet containing known syntax errors, the explanation should identify and describe at least one syntax error.

**Validates: Requirements 2.3**

### Property 6: History Persistence

*For any* successfully generated explanation, saving it to history and then immediately retrieving the user's history should include that explanation with matching query text and timestamp.

**Validates: Requirements 5.1, 5.5**

### Property 7: History Chronological Ordering

*For any* user with multiple history entries created at different times, retrieving their history should return entries in reverse chronological order (newest first).

**Validates: Requirements 5.2**

### Property 8: History Search Accuracy

*For any* history entry containing a specific search term, searching for that term should return that entry in the results.

**Validates: Requirements 5.3**

### Property 9: History Deletion Completeness

*For any* history entry, after deleting it, subsequent attempts to retrieve that specific entry should fail, and it should not appear in the user's history list.

**Validates: Requirements 5.4**

### Property 10: Code Block Formatting

*For any* explanation containing code snippets, the rendered output should wrap code in proper code block elements with language specification for syntax highlighting.

**Validates: Requirements 6.3**

### Property 11: Loading State Visibility

*For any* query submission, the UI should display a loading indicator immediately after submission and hide it once the explanation is received or an error occurs.

**Validates: Requirements 6.2**

### Property 12: AI Request Formatting

*For any* query submitted to the AI service, the request should include the properly formatted prompt template for the query type (code, concept, or error) and all provided context.

**Validates: Requirements 7.1**

### Property 13: AI Retry Exhaustion

*For any* AI service request that fails, the system should attempt exactly 3 retries before returning an error to the user, with each retry logged.

**Validates: Requirements 7.3**

### Property 14: AI Interaction Logging

*For any* AI service request (successful or failed), the system should create a log entry containing the request details, response status, and token usage.

**Validates: Requirements 7.4, 7.5**

### Property 15: Cache Hit Consistency

*For any* query that has been successfully processed and cached, submitting the identical query again (same text, type, and language) should return a cached result without calling the AI service.

**Validates: Requirements 8.4**

### Property 16: Rate Limit Enforcement

*For any* user exceeding their rate limit (20 queries per hour for free tier), subsequent requests should be rejected with a 403 status code and a descriptive error message including retry timing.

**Validates: Requirements 9.5**

### Property 17: Input Validation and Error Messages

*For any* invalid input (empty query, oversized query, missing required fields), the system should reject the request and return a structured error response with a human-friendly message and error code.

**Validates: Requirements 10.1, 10.3**

### Property 18: Query Length Validation

*For any* query exceeding 10,000 characters, the system should reject it with a 413 status code and specify the maximum allowed length in the error message.

**Validates: Requirements 10.3**

## Integration Points

### AWS Services Integration

**CloudFront + S3**:
- Static website hosting for React frontend
- Global CDN for low-latency access
- Automatic HTTPS with ACM certificates

**API Gateway**:
- REST API with Lambda proxy integration
- Request/response transformation
- Built-in throttling and API keys
- CORS configuration for frontend domain

**Lambda Functions**:
- Node.js 18.x runtime
- Environment variables for configuration
- IAM roles for service access
- CloudWatch Logs integration

**DynamoDB**:
- On-demand billing for cost efficiency
- Point-in-time recovery enabled
- Encryption at rest with AWS KMS
- Global secondary indexes for queries

**ElastiCache (Redis)**:
- Single-node cluster for MVP (t3.micro)
- Encryption in transit
- Automatic failover disabled (MVP)
- VPC security groups for access control

**SQS**:
- Standard queue for async processing
- Dead letter queue for failed messages
- Message retention: 4 days
- Visibility timeout: 60 seconds

### External Services Integration

**OpenAI API**:
- Model: GPT-4 (for quality) or GPT-3.5-turbo (for cost)
- API key stored in AWS Secrets Manager
- Timeout: 30 seconds
- Max tokens: 2000 per request

**Email Service (AWS SES)**:
- For password reset emails
- Verified sender domain
- Bounce and complaint handling
- Template-based emails

## Security Considerations

### Authentication and Authorization

**JWT Token Structure**:
```typescript
interface JWTPayload {
  userId: string
  email: string
  iat: number              // Issued at
  exp: number              // Expires at (24 hours)
  tier: "free" | "paid"
}
```

**Token Validation**:
- Signature verification using HS256
- Expiration check on every request
- Token blacklist in Redis for logout

### Input Sanitization

**Query Validation**:
- Maximum length: 10,000 characters
- Strip HTML tags and scripts
- Validate UTF-8 encoding
- Check for SQL injection patterns (defense in depth)

**Email Validation**:
- RFC 5322 compliant regex
- Domain MX record verification (optional)
- Disposable email detection (optional)

### Rate Limiting Strategy

**Implementation**:
```typescript
interface RateLimitConfig {
  windowSize: number        // 3600 seconds (1 hour)
  maxRequests: number       // 20 for free, 100 for paid
  keyPrefix: string         // "ratelimit:query:"
}

// Redis sliding window counter
async function checkRateLimit(userId: string, config: RateLimitConfig): Promise<boolean> {
  const key = `${config.keyPrefix}${userId}`
  const now = Date.now()
  const windowStart = now - (config.windowSize * 1000)
  
  // Remove old entries
  await redis.zremrangebyscore(key, 0, windowStart)
  
  // Count requests in window
  const count = await redis.zcard(key)
  
  if (count >= config.maxRequests) {
    return false
  }
  
  // Add current request
  await redis.zadd(key, now, `${now}:${Math.random()}`)
  await redis.expire(key, config.windowSize)
  
  return true
}
```

### Data Protection

**Sensitive Data Handling**:
- Passwords: bcrypt with salt rounds = 12
- JWT secrets: Stored in AWS Secrets Manager
- API keys: Environment variables, never in code
- User queries: Encrypted at rest in DynamoDB

**Data Retention**:
- Active user data: Indefinite
- Deleted account data: Purged within 30 days
- Logs: Retained for 90 days
- Cache: TTL-based expiration (1-7 days)

## Deployment Architecture

### Infrastructure as Code

**AWS CDK Stack Structure**:
```
lib/
├── learnify-stack.ts           # Main stack
├── constructs/
│   ├── frontend-construct.ts   # S3 + CloudFront
│   ├── api-construct.ts        # API Gateway + Lambdas
│   ├── database-construct.ts   # DynamoDB tables
│   └── cache-construct.ts      # ElastiCache Redis
└── config/
    ├── dev.ts                  # Development config
    └── prod.ts                 # Production config
```

### Environment Configuration

**Development Environment**:
- Single AWS region (us-east-1)
- Minimal resources (t3.micro, on-demand)
- Debug logging enabled
- CORS: Allow all origins
- Cost: ~$50/month

**Production Environment**:
- Multi-region (future)
- Auto-scaling enabled
- Error-only logging
- CORS: Specific domain only
- Cost: ~$200-500/month (depending on usage)

### CI/CD Pipeline

**GitHub Actions Workflow**:
1. **Test**: Run unit tests and property tests
2. **Build**: Compile TypeScript, bundle frontend
3. **Deploy**: CDK deploy to target environment
4. **Smoke Test**: Verify critical endpoints
5. **Rollback**: Automatic rollback on failure

### Monitoring and Observability

**CloudWatch Metrics**:
- API request count and latency
- Lambda invocation count and duration
- DynamoDB read/write capacity
- Cache hit/miss ratio
- AI API token usage and cost

**CloudWatch Alarms**:
- API error rate > 5%
- Lambda timeout rate > 1%
- DynamoDB throttling events
- Cache memory usage > 80%

**Logging Strategy**:
- Structured JSON logs
- Correlation IDs for request tracing
- Log levels: ERROR, WARN, INFO, DEBUG
- Sensitive data redaction

## Performance Optimization

### Frontend Optimization

**Code Splitting**:
- Route-based splitting (Auth, Query, History)
- Lazy loading for non-critical components
- Vendor bundle separation

**Caching Strategy**:
- Service worker for offline capability (future)
- LocalStorage for user preferences
- SessionStorage for temporary state

### Backend Optimization

**Lambda Cold Start Mitigation**:
- Provisioned concurrency for critical functions (production)
- Minimal dependencies in Lambda packages
- Connection pooling for DynamoDB

**Database Query Optimization**:
- Use GSIs for non-primary key queries
- Batch operations where possible
- Consistent reads only when necessary

**Cache Optimization**:
- Cache warming for common queries
- Compression for large explanations
- TTL tuning based on hit rates

## Future Enhancements

### Phase 2 Features

**IDE Integration**:
- VS Code extension
- IntelliJ plugin
- Inline explanations in editor

**Advanced Learning**:
- Learning path recommendations
- Progress tracking and analytics
- Spaced repetition for concepts

**Collaboration**:
- Shared explanation collections
- Team workspaces
- Annotation and comments

### Scalability Improvements

**Multi-Region Deployment**:
- DynamoDB global tables
- CloudFront edge locations
- Regional Lambda deployments

**Advanced Caching**:
- CDN caching for common queries
- Predictive cache warming
- Distributed cache with Redis Cluster

**Cost Optimization**:
- Fine-tuned model for common queries
- Batch processing for non-urgent requests
- Tiered pricing based on usage
