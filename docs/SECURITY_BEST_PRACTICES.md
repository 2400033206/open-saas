# Security Best Practices

## Authentication & Authorization

- Use strong passwords (12+ chars, mix of uppercase, lowercase, numbers, symbols)
- Implement rate limiting on login endpoints
- Use secure session management
- Implement JWT token expiration
- Don't store passwords in plaintext

## Data Protection

- Always use HTTPS/TLS for data transmission
- Encrypt sensitive data at rest
- Use environment variables for secrets (not in code)
- Implement data validation on all inputs
- Use parameterized queries to prevent SQL injection

## API Security

- Implement CORS properly
- Use API rate limiting
- Validate API requests
- Use strong authentication tokens
- Log all API access

## Dependency Management

- Keep dependencies updated
- Run security audits: `npm audit`
- Review package.json for vulnerabilities
- Use lock files (package-lock.json)

## General Practices

- Enable HTTPS only
- Implement CSP headers
- Sanitize user input
- Don't expose stack traces in production
- Keep secrets out of version control
