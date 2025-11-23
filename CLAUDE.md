# CLAUDE.md - AI Assistant Guide for backend-service-2

> **Last Updated:** 2025-11-23
> **Repository:** thanhquan3010/backend-service-2
> **Purpose:** Comprehensive guide for AI assistants working on this backend service

---

## 📋 Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [Testing Strategy](#testing-strategy)
6. [Common Commands](#common-commands)
7. [AI Assistant Guidelines](#ai-assistant-guidelines)
8. [Troubleshooting](#troubleshooting)

---

## 🎯 Repository Overview

### Project Status
**NOTICE:** This repository is currently in initial setup phase. This CLAUDE.md file will be updated as the codebase develops.

### Expected Stack (To be confirmed)
- **Runtime:** Node.js / Python / Go (TBD)
- **Framework:** Express / FastAPI / Gin (TBD)
- **Database:** PostgreSQL / MongoDB / MySQL (TBD)
- **Cache:** Redis (TBD)
- **Message Queue:** RabbitMQ / Kafka (TBD)

### Purpose
This is the second iteration of a backend service, suggesting lessons learned from a previous version. Key goals likely include:
- Improved architecture and scalability
- Better error handling and observability
- Enhanced security practices
- Optimized performance

---

## 📁 Codebase Structure

**Note:** Structure will be updated once codebase is established.

### Expected Directory Structure

```
backend-service-2/
├── src/                    # Source code
│   ├── api/               # API routes and controllers
│   ├── services/          # Business logic layer
│   ├── models/            # Data models/schemas
│   ├── middleware/        # Express/framework middleware
│   ├── utils/             # Utility functions
│   ├── config/            # Configuration files
│   └── database/          # Database connection and migrations
├── tests/                 # Test files
│   ├── unit/             # Unit tests
│   ├── integration/      # Integration tests
│   └── e2e/              # End-to-end tests
├── docs/                  # Documentation
├── scripts/               # Build and deployment scripts
├── .github/              # GitHub workflows and templates
└── infrastructure/       # IaC files (Terraform, Docker, K8s)
```

### Key Files to Watch
- `package.json` / `requirements.txt` / `go.mod` - Dependencies
- `docker-compose.yml` - Local development environment
- `Dockerfile` - Container configuration
- `.env.example` - Environment variable template
- `tsconfig.json` / `pyproject.toml` - Language configuration

---

## 🔄 Development Workflows

### Branch Strategy
- **Main Branch:** `main` (or `master`)
- **Feature Branches:** `feature/description` or `claude/session-id`
- **Bug Fixes:** `fix/description`
- **Hotfixes:** `hotfix/description`

### Git Workflow
1. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes with Incremental Commits**
   - Commit often with descriptive messages
   - Follow conventional commits: `feat:`, `fix:`, `docs:`, `refactor:`, etc.

3. **Push to Remote**
   ```bash
   git push -u origin feature/your-feature-name
   ```

4. **Create Pull Request**
   - Use PR template if available
   - Include description, testing steps, and screenshots if applicable

### Code Review Process
- All code must be reviewed before merging
- Address all comments and suggestions
- Ensure CI/CD checks pass
- Get at least one approval

---

## 📏 Key Conventions

### Code Style
**To be established based on chosen stack:**

#### General Principles
- **Consistency:** Follow existing patterns in the codebase
- **Readability:** Write self-documenting code with clear variable names
- **Simplicity:** Avoid over-engineering; solve the immediate problem
- **SOLID Principles:** Single responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion

#### Naming Conventions
- **Variables/Functions:** camelCase or snake_case (language-dependent)
- **Classes:** PascalCase
- **Constants:** UPPER_SNAKE_CASE
- **Files:** kebab-case or snake_case for modules
- **Database Tables:** plural, snake_case (e.g., `user_accounts`)
- **API Endpoints:** RESTful, kebab-case (e.g., `/api/user-profiles`)

#### API Design
- **RESTful Conventions:**
  - `GET` - Retrieve resources
  - `POST` - Create resources
  - `PUT/PATCH` - Update resources
  - `DELETE` - Remove resources
- **Response Format:**
  ```json
  {
    "success": true,
    "data": {},
    "message": "Operation successful",
    "timestamp": "2025-11-23T12:00:00Z"
  }
  ```
- **Error Format:**
  ```json
  {
    "success": false,
    "error": {
      "code": "ERROR_CODE",
      "message": "Human-readable message",
      "details": {}
    },
    "timestamp": "2025-11-23T12:00:00Z"
  }
  ```

#### Error Handling
- Use custom error classes/types
- Always log errors with context
- Return appropriate HTTP status codes
- Never expose sensitive information in errors
- Implement global error handler

#### Security Best Practices
- **Input Validation:** Validate and sanitize all inputs
- **Authentication:** Use JWT or session-based auth
- **Authorization:** Implement RBAC (Role-Based Access Control)
- **SQL Injection:** Use parameterized queries/ORMs
- **XSS Prevention:** Sanitize outputs
- **Rate Limiting:** Implement rate limiting on APIs
- **Secrets Management:** Never commit secrets; use environment variables
- **HTTPS Only:** Enforce HTTPS in production
- **CORS:** Configure CORS properly

#### Database Conventions
- Use migrations for schema changes
- Index frequently queried columns
- Use transactions for multi-step operations
- Implement soft deletes where appropriate
- Document complex queries

---

## 🧪 Testing Strategy

### Testing Pyramid
1. **Unit Tests** (70%)
   - Test individual functions/methods
   - Mock external dependencies
   - Fast execution

2. **Integration Tests** (20%)
   - Test interactions between components
   - Use test database
   - Test API endpoints

3. **E2E Tests** (10%)
   - Test complete user flows
   - Use staging environment
   - Critical paths only

### Test Coverage Goals
- Minimum: 80% code coverage
- Critical paths: 100% coverage
- New features: Must include tests

### Testing Commands (To be updated)
```bash
# Run all tests
npm test / pytest / go test

# Run with coverage
npm run test:coverage

# Run specific test suite
npm test -- --grep "User Service"

# Run in watch mode
npm run test:watch
```

---

## 🛠 Common Commands

### Setup (To be updated when stack is chosen)
```bash
# Install dependencies
npm install / pip install -r requirements.txt / go mod download

# Setup environment
cp .env.example .env

# Run database migrations
npm run migrate / alembic upgrade head / migrate -up

# Seed database (if applicable)
npm run seed
```

### Development
```bash
# Start development server
npm run dev / python main.py / go run main.go

# Start with docker-compose
docker-compose up

# Watch for changes
npm run watch

# Lint code
npm run lint / flake8 / golangci-lint run

# Format code
npm run format / black . / gofmt -w .
```

### Database
```bash
# Create migration
npm run migrate:create / alembic revision

# Run migrations
npm run migrate:up / alembic upgrade head

# Rollback migration
npm run migrate:down / alembic downgrade -1

# Reset database
npm run db:reset
```

### Build & Deploy
```bash
# Build for production
npm run build / python -m build / go build

# Run in production mode
npm start / gunicorn / ./binary

# Docker build
docker build -t backend-service-2 .

# Docker run
docker run -p 3000:3000 backend-service-2
```

---

## 🤖 AI Assistant Guidelines

### When Working on This Codebase

#### 1. **Always Read Before Modifying**
- Never propose changes to code you haven't read
- Understand the context and existing patterns
- Check for similar implementations elsewhere

#### 2. **Follow Existing Patterns**
- Match the coding style of surrounding code
- Use established architectural patterns
- Don't introduce new patterns without discussion

#### 3. **Security First**
- Review changes for security vulnerabilities
- Check OWASP Top 10 vulnerabilities
- Validate inputs, escape outputs
- Never log sensitive data

#### 4. **Avoid Over-Engineering**
- Solve the immediate problem
- Don't add features that weren't requested
- Keep it simple and maintainable
- Three similar lines are better than premature abstraction

#### 5. **Testing is Mandatory**
- Write tests for new features
- Update tests when modifying existing code
- Ensure tests pass before committing
- Don't skip test failures

#### 6. **Documentation**
- Update CLAUDE.md when patterns change
- Document complex logic with comments
- Keep README.md current
- Update API documentation

#### 7. **Git Hygiene**
- Write clear commit messages
- Make atomic commits
- Don't commit commented-out code
- Don't commit node_modules, .env, or build artifacts

#### 8. **Error Messages**
- Provide actionable error messages
- Include context in logs
- Use appropriate log levels
- Don't expose stack traces to users

#### 9. **Performance Considerations**
- Consider N+1 query problems
- Use pagination for large datasets
- Implement caching where appropriate
- Profile before optimizing

#### 10. **Code Review Mindset**
- Think about maintainability
- Consider edge cases
- Check for backwards compatibility
- Ensure changes are backwards compatible unless breaking changes are intended

### Task Planning
For complex tasks:
1. Use TodoWrite to create a task list
2. Break down into atomic steps
3. Mark tasks as in_progress before starting
4. Mark as completed immediately after finishing
5. Only one task should be in_progress at a time

### Common Pitfalls to Avoid
- ❌ Committing without testing
- ❌ Hardcoding configuration values
- ❌ Ignoring error handling
- ❌ Creating god classes/functions
- ❌ Mixing business logic with presentation
- ❌ Not cleaning up after refactoring
- ❌ Leaving TODO comments without tickets
- ❌ Copying code without understanding it

### When to Ask for Clarification
- Ambiguous requirements
- Multiple valid implementation approaches
- Breaking changes required
- Security implications
- Performance trade-offs
- Database schema changes

---

## 🔍 Troubleshooting

### Common Issues (To be updated as they arise)

#### Issue: Dependencies not installing
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

#### Issue: Database connection fails
- Check `.env` file has correct credentials
- Ensure database server is running
- Verify network connectivity
- Check firewall rules

#### Issue: Tests failing locally but passing in CI
- Check Node.js / Python / Go version matches CI
- Ensure environment variables are set
- Clean build artifacts and retry

#### Issue: Port already in use
```bash
# Find process using port
lsof -i :3000
# Kill process
kill -9 <PID>
```

---

## 📚 Additional Resources

### Documentation Links (To be added)
- API Documentation: TBD
- Architecture Diagrams: TBD
- Database Schema: TBD
- Deployment Guide: TBD

### External Resources
- [REST API Best Practices](https://restfulapi.net/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)

---

## 📝 Changelog

### 2025-11-23
- Initial CLAUDE.md created
- Template structure established
- Awaiting codebase development to fill in specifics

---

## 🤝 Contributing

This CLAUDE.md file should be updated whenever:
- New architectural patterns are introduced
- Development workflows change
- Common issues are discovered and resolved
- New conventions are established
- Stack/framework decisions are made

**AI Assistants:** When you make significant changes to the codebase or discover new patterns, update this file to help future assistants understand the project better.

---

## ⚠️ Important Notes for AI Assistants

1. **This repository is in initial setup phase** - Many sections are TBD
2. **Update this file** as the codebase develops
3. **Always check git status** before making changes
4. **Use the designated branch** for all development: `claude/claude-md-mibnhm6mrqzylvg4-01NT9q35mnzsW1p97Nmc2oK2`
5. **Commit and push** when tasks are complete
6. **Never force push** to main/master
7. **Ask questions** when requirements are unclear

---

*This document is a living guide. Keep it updated and accurate.*
