# Testing Guide for Open SaaS

## Unit Tests

Run unit tests with:

```bash
npm run test
```

## Integration Tests

```bash
npm run test:integration
```

## End-to-End Tests

```bash
npm run test:e2e
```

## Coverage

```bash
npm run test:coverage
```

## Writing Tests

Use Jest for testing. Example:

```typescript
describe('User API', () => {
  it('should create a new user', async () => {
    const user = await createUser({
      email: 'test@example.com',
      password: 'password123'
    });
    expect(user.email).toBe('test@example.com');
  });
});
```

## Best Practices

- Write tests alongside code
- Aim for 80%+ coverage
- Test edge cases
- Mock external services
- Use descriptive test names
