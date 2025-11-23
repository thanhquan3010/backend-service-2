# CLAUDE.md - AI Assistant Guide for backend-service-2

> **Last Updated**: 2025-11-23
> **Repository**: backend-service-2
> **Status**: New Repository - Initial Setup Phase

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Technology Stack](#technology-stack)
3. [Project Structure](#project-structure)
4. [Development Workflows](#development-workflows)
5. [Coding Conventions](#coding-conventions)
6. [API Design Patterns](#api-design-patterns)
7. [Database Guidelines](#database-guidelines)
8. [Testing Strategy](#testing-strategy)
9. [Security Practices](#security-practices)
10. [Deployment & Infrastructure](#deployment--infrastructure)
11. [Common Tasks](#common-tasks)
12. [Troubleshooting](#troubleshooting)

---

## Repository Overview

### Purpose
This is a backend service repository. **[TO BE UPDATED]**: Define the specific business domain and responsibilities of this service.

### Current Status
🚧 **New Repository** - This is a freshly initialized repository with no code yet.

### Key Responsibilities
**[TO BE UPDATED]** - Document what this service is responsible for:
- Core business logic domains
- API endpoints it provides
- External services it integrates with
- Data it manages

---

## Technology Stack

### Core Technologies
**[TO BE UPDATED]** - Document the tech stack once established. Common options include:

- **Language**: Node.js/TypeScript, Python, Java, Go, Rust, etc.
- **Framework**: Express, NestJS, FastAPI, Spring Boot, Gin, Actix, etc.
- **Database**: PostgreSQL, MySQL, MongoDB, etc.
- **ORM/Query Builder**: Prisma, TypeORM, SQLAlchemy, GORM, etc.
- **Authentication**: JWT, OAuth2, Passport, etc.
- **API Protocol**: REST, GraphQL, gRPC, etc.

### Development Tools
**[TO BE UPDATED]**:
- **Package Manager**: npm, yarn, pnpm, pip, cargo, etc.
- **Code Quality**: ESLint, Prettier, Black, Clippy, etc.
- **Testing**: Jest, pytest, JUnit, etc.
- **Build Tools**: Webpack, Vite, Babel, etc.

### Infrastructure
**[TO BE UPDATED]**:
- **Containerization**: Docker, Podman
- **Orchestration**: Kubernetes, Docker Compose
- **CI/CD**: GitHub Actions, GitLab CI, Jenkins
- **Cloud Provider**: AWS, GCP, Azure, etc.

---

## Project Structure

### Expected Directory Layout

Once the project is initialized, document the directory structure. Example template:

```
backend-service-2/
├── src/                    # Source code
│   ├── api/               # API routes and controllers
│   ├── services/          # Business logic layer
│   ├── models/            # Data models
│   ├── repositories/      # Data access layer
│   ├── middleware/        # Express/framework middleware
│   ├── utils/             # Utility functions
│   └── config/            # Configuration management
├── tests/                 # Test files
│   ├── unit/             # Unit tests
│   ├── integration/      # Integration tests
│   └── e2e/              # End-to-end tests
├── migrations/            # Database migrations
├── scripts/               # Development and deployment scripts
├── docs/                  # Additional documentation
├── .env.example          # Environment variables template
├── package.json          # Dependencies (Node.js)
└── README.md             # Project documentation
```

### Key Directories

**[TO BE UPDATED]** - Document each directory's purpose:

- **`src/api/`**: REST/GraphQL endpoints, request validation, response formatting
- **`src/services/`**: Business logic, domain operations
- **`src/models/`**: Database schemas, entity definitions
- **`src/repositories/`**: Database queries, data access abstractions
- **`src/middleware/`**: Authentication, logging, error handling
- **`src/config/`**: Environment-specific configurations

---

## Development Workflows

### Getting Started

**[TO BE UPDATED]** - Once the project is set up, document:

```bash
# 1. Clone the repository
git clone <repository-url>
cd backend-service-2

# 2. Install dependencies
npm install  # or equivalent for your stack

# 3. Set up environment variables
cp .env.example .env
# Edit .env with your local configuration

# 4. Set up the database
npm run db:setup  # or equivalent

# 5. Run migrations
npm run migrate  # or equivalent

# 6. Start development server
npm run dev
```

### Branch Strategy

- **Main Branch**: `main` or `master` (protected)
- **Feature Branches**: `feature/<descriptive-name>`
- **Bug Fix Branches**: `fix/<issue-description>`
- **AI Assistant Branches**: `claude/<session-id>` (auto-generated)

**Important**: Always develop on the designated branch provided in task context.

### Commit Conventions

Follow conventional commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code refactoring
- `docs`: Documentation changes
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Example**:
```
feat(auth): add JWT token refresh endpoint

Implement token refresh logic to extend user sessions
without requiring re-authentication.

Closes #123
```

### Pull Request Process

1. **Create Feature Branch**: From the current branch or main
2. **Develop & Test**: Ensure all tests pass
3. **Commit Changes**: Follow commit conventions
4. **Push to Remote**: `git push -u origin <branch-name>`
5. **Create PR**: Via GitHub UI or `gh` CLI (if available)
6. **Code Review**: Address reviewer feedback
7. **Merge**: Once approved

---

## Coding Conventions

### General Principles

1. **Keep It Simple**: Avoid over-engineering
2. **Write Self-Documenting Code**: Use clear variable/function names
3. **Single Responsibility**: Each function/class should do one thing well
4. **DRY (Don't Repeat Yourself)**: Extract common logic into reusable functions
5. **YAGNI (You Aren't Gonna Need It)**: Don't add functionality until needed

### Code Style

**[TO BE UPDATED]** - Document language-specific conventions:

#### Naming Conventions
- **Variables/Functions**: camelCase (JavaScript/TypeScript) or snake_case (Python)
- **Classes**: PascalCase
- **Constants**: UPPER_SNAKE_CASE
- **Files**: kebab-case or snake_case
- **Interfaces/Types**: PascalCase with descriptive names

#### File Organization
- One primary export per file (for classes/components)
- Group related imports together
- Separate third-party imports from local imports
- Order: imports → constants → types → main code → exports

#### Comments
- Use comments to explain "why", not "what"
- Add JSDoc/docstrings for public APIs
- Keep comments up-to-date with code changes
- Don't comment obvious code

### Error Handling

**[TO BE UPDATED]** - Document error handling patterns:

```typescript
// Example pattern (adjust for your stack)
class AppError extends Error {
  constructor(
    public statusCode: number,
    message: string,
    public isOperational = true
  ) {
    super(message);
  }
}

// Usage
throw new AppError(404, 'User not found');
```

### Async Patterns

**[TO BE UPDATED]** - Document async/await conventions:

- Prefer async/await over callbacks
- Always handle promise rejections
- Use try-catch for async operations
- Consider Promise.all() for parallel operations

---

## API Design Patterns

### RESTful Conventions

**[TO BE UPDATED]** - Document API design:

#### Endpoint Naming
- Use nouns for resources: `/users`, `/orders`, `/products`
- Use HTTP verbs appropriately:
  - `GET`: Retrieve resource(s)
  - `POST`: Create new resource
  - `PUT`: Update entire resource
  - `PATCH`: Update partial resource
  - `DELETE`: Remove resource

#### URL Structure
```
GET    /api/v1/users              # List users
GET    /api/v1/users/:id          # Get specific user
POST   /api/v1/users              # Create user
PUT    /api/v1/users/:id          # Update user
PATCH  /api/v1/users/:id          # Partial update
DELETE /api/v1/users/:id          # Delete user
```

#### Response Format

**[TO BE UPDATED]** - Standardize response structure:

```json
{
  "success": true,
  "data": { ... },
  "message": "Operation successful",
  "metadata": {
    "page": 1,
    "limit": 20,
    "total": 100
  }
}
```

#### Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  }
}
```

### Request Validation

**[TO BE UPDATED]** - Document validation approach:
- Use validation libraries (Joi, Zod, class-validator, Pydantic)
- Validate at controller/route level
- Return clear validation error messages

### Authentication & Authorization

**[TO BE UPDATED]** - Document auth patterns:

#### Authentication
- JWT tokens in Authorization header: `Bearer <token>`
- Token refresh mechanism
- Token expiration handling

#### Authorization
- Role-based access control (RBAC)
- Permission-based checks
- Middleware for route protection

---

## Database Guidelines

### Schema Design

**[TO BE UPDATED]** - Document database schema conventions:

#### Naming Conventions
- Tables: plural, snake_case (e.g., `user_profiles`)
- Columns: snake_case (e.g., `created_at`)
- Primary keys: `id` (UUID or auto-increment)
- Foreign keys: `<table>_id` (e.g., `user_id`)
- Timestamps: `created_at`, `updated_at`, `deleted_at` (if soft delete)

#### Indexing Strategy
- Index foreign keys
- Index columns used in WHERE clauses frequently
- Composite indexes for multi-column queries
- Avoid over-indexing (impacts write performance)

### Migrations

**[TO BE UPDATED]** - Document migration workflow:

```bash
# Create new migration
npm run migration:create <name>

# Run migrations
npm run migrate

# Rollback last migration
npm run migrate:rollback

# Check migration status
npm run migrate:status
```

**Migration Best Practices**:
- Never modify existing migrations
- Make migrations reversible (down migrations)
- Test migrations on dev/staging before production
- Include data migrations separately from schema changes

### Query Patterns

**[TO BE UPDATED]** - Document query conventions:

- Use ORM/query builder for most queries
- Use raw SQL for complex queries (document why)
- Always use parameterized queries (prevent SQL injection)
- Optimize N+1 queries with eager loading
- Use transactions for multi-step operations

---

## Testing Strategy

### Test Pyramid

**[TO BE UPDATED]** - Document testing approach:

```
         /\
        /  \  E2E Tests (Few)
       /____\
      /      \
     / Integ. \ Integration Tests (Some)
    /  Tests   \
   /____________\
  /              \
 /  Unit Tests    \ Unit Tests (Many)
/__________________\
```

### Unit Tests

**[TO BE UPDATED]**:
- Test individual functions/methods in isolation
- Mock external dependencies
- Aim for high code coverage (80%+ recommended)
- Fast execution time

```typescript
// Example structure
describe('UserService', () => {
  describe('createUser', () => {
    it('should create a user with valid data', async () => {
      // Test implementation
    });

    it('should throw error for duplicate email', async () => {
      // Test implementation
    });
  });
});
```

### Integration Tests

**[TO BE UPDATED]**:
- Test interactions between components
- Use test database
- Test API endpoints end-to-end
- Verify database operations

### E2E Tests

**[TO BE UPDATED]**:
- Test complete user workflows
- Use production-like environment
- Critical paths only

### Running Tests

```bash
# Run all tests
npm test

# Run unit tests only
npm run test:unit

# Run integration tests
npm run test:integration

# Run with coverage
npm run test:coverage

# Watch mode for development
npm run test:watch
```

---

## Security Practices

### Input Validation

- **Always validate user input**
- Sanitize data before processing
- Use type-safe validation libraries
- Whitelist allowed values when possible

### Authentication Security

**[TO BE UPDATED]**:
- Hash passwords with bcrypt/argon2 (never store plaintext)
- Implement rate limiting on auth endpoints
- Use secure session management
- Implement CSRF protection for web apps
- Use HTTPS in production

### API Security

- **Never expose sensitive data** in responses
- Implement rate limiting
- Use CORS appropriately
- Sanitize error messages (don't leak internal details)
- Implement request size limits
- Use security headers (helmet.js, etc.)

### Common Vulnerabilities to Avoid

1. **SQL Injection**: Use parameterized queries
2. **XSS**: Sanitize user input, escape output
3. **CSRF**: Use tokens for state-changing operations
4. **Authentication Bypass**: Verify auth on every protected route
5. **Insecure Dependencies**: Regularly update dependencies
6. **Information Disclosure**: Don't expose stack traces in production

### Environment Variables

- **Never commit secrets** to version control
- Use `.env` for local development
- Use secret management services in production (AWS Secrets Manager, etc.)
- Validate required env vars on startup

---

## Deployment & Infrastructure

### Environment Configuration

**[TO BE UPDATED]** - Document environments:

- **Development**: Local development environment
- **Staging**: Production-like testing environment
- **Production**: Live environment

### Docker

**[TO BE UPDATED]** - Document containerization:

```dockerfile
# Example Dockerfile structure
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

### CI/CD Pipeline

**[TO BE UPDATED]** - Document build/deployment process:

1. **On PR**: Run linter, tests, build
2. **On Merge to Main**: Deploy to staging
3. **On Tag/Release**: Deploy to production

### Health Checks

**[TO BE UPDATED]** - Implement health check endpoints:

```
GET /health        # Basic health check
GET /health/ready  # Readiness check (DB connections, etc.)
GET /health/live   # Liveness check
```

---

## Common Tasks

### Adding a New API Endpoint

**[TO BE UPDATED]** - Document step-by-step process:

1. Define route in `src/api/routes/`
2. Create controller method
3. Implement service layer logic
4. Add repository methods if needed
5. Create/update database models
6. Add validation schema
7. Write unit and integration tests
8. Update API documentation

### Adding a New Database Model

**[TO BE UPDATED]**:

1. Create model definition in `src/models/`
2. Create migration file
3. Run migration on dev database
4. Create repository methods
5. Write tests for repository
6. Update related services

### Adding Authentication to an Endpoint

**[TO BE UPDATED]**:

```typescript
// Example (adjust for your framework)
router.get('/protected', authMiddleware, controller.method);
```

### Debugging Common Issues

**[TO BE UPDATED]** - Document debugging approaches:

- Check application logs
- Verify environment variables
- Confirm database connectivity
- Check network/firewall rules
- Review recent code changes

---

## Troubleshooting

### Database Connection Issues

**[TO BE UPDATED]**:
- Verify connection string format
- Check database credentials
- Ensure database server is running
- Verify network access/firewall rules
- Check connection pool settings

### Performance Issues

**[TO BE UPDATED]**:
- Enable query logging
- Use database query analyzer
- Check for N+1 queries
- Review index usage
- Profile slow endpoints
- Check memory usage
- Review caching strategy

### Testing Failures

**[TO BE UPDATED]**:
- Run tests in isolation to identify flaky tests
- Check test database state
- Verify test data setup/teardown
- Review async timing issues
- Check for test interdependencies

---

## AI Assistant Guidelines

### When Making Changes

1. **Read Before Writing**: Always read files before modifying
2. **Understand Context**: Explore related code before implementing
3. **Follow Patterns**: Match existing code patterns and conventions
4. **Test Changes**: Run tests after making changes
5. **Minimal Changes**: Only change what's necessary
6. **Security First**: Watch for security vulnerabilities

### Code Review Checklist

Before committing changes, verify:

- [ ] Code follows project conventions
- [ ] No security vulnerabilities introduced
- [ ] Tests are passing
- [ ] No unnecessary dependencies added
- [ ] Error handling is appropriate
- [ ] Code is self-documenting or has necessary comments
- [ ] No debugging code left in (console.logs, etc.)
- [ ] Environment variables are not hardcoded

### Common Pitfalls to Avoid

1. **Over-engineering**: Don't add features not requested
2. **Breaking Changes**: Maintain backward compatibility
3. **Incomplete Features**: Finish what you start
4. **Ignoring Tests**: Always run and update tests
5. **Security Oversights**: Validate input, handle auth properly
6. **Poor Error Messages**: Provide helpful error messages

### Best Practices

- **Use TodoWrite tool** for multi-step tasks
- **Run commands in parallel** when possible
- **Use specialized tools** (Read, Edit, Write) over bash
- **Be explicit** with file paths (absolute, not relative)
- **Commit with clear messages** following conventions
- **Push to correct branch** as specified in task context

---

## Maintenance Notes

### Updating This Document

This CLAUDE.md file should be updated:

- When adding new major features or patterns
- When changing technology stack or architecture
- When establishing new conventions or best practices
- When adding new development workflows
- After significant refactoring
- When onboarding new team members

Keep this document concise and focused on what AI assistants need to know to work effectively on this codebase.

### Next Steps for This Repository

As this is a new repository, the next steps are likely:

1. **Initialize the project**: Choose tech stack and set up initial structure
2. **Configure development environment**: Set up linters, formatters, testing
3. **Set up database**: Choose and configure database system
4. **Implement core features**: Build initial functionality
5. **Update this document**: Fill in the [TO BE UPDATED] sections as the project evolves

---

**Document Version**: 1.0.0
**Last Updated**: 2025-11-23
**Maintained By**: Development Team & AI Assistants
