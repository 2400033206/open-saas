# Error Handling Best Practices

## HTTP Status Codes

- **200**: Success
- **201**: Created  
- **400**: Bad Request
- **401**: Unauthorized
- **403**: Forbidden
- **404**: Not Found
- **500**: Server Error

## Error Response Format

```json
{
  "error": "Error message",
  "code": "ERROR_CODE",
  "details": {}
}
```

## Exception Handling

```typescript
try {
  // operation
} catch (error) {
  logger.error('Operation failed', error);
  throw new AppError('Operation failed', 500);
}
```

## Logging

- Log all errors
- Include stack traces  
- Don't log sensitive data
