# API Authentication

## Overview

Open SaaS uses JWT (JSON Web Tokens) for API authentication. All requests to protected endpoints require a valid JWT token.

## Getting Started

### 1. Obtain Authentication Token

Perform login request to get JWT token:

```bash
curl -X POST http://localhost:3001/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "password"}'
```

### 2. Use Token in Requests

Include token in Authorization header:

```bash
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  http://localhost:3001/api/protected-endpoint
```

## Token Expiration

- Access tokens expire after 24 hours
- Use refresh endpoint to get new token

```bash
curl -X POST http://localhost:3001/auth/refresh \
  -H "Authorization: Bearer REFRESH_TOKEN"
```

## Security Best Practices

- Never expose tokens in URLs
- Use HTTPS only in production
- Store tokens securely (httpOnly cookies recommended)
- Implement token rotation
- Handle token expiration gracefully
