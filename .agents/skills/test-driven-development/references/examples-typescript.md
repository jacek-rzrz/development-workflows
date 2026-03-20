# TDD Examples — TypeScript

## TDD Cycle Example

### RED — Failing test

```typescript
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = async () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```

### Verify RED

```bash
npm test -- --testPathPattern=path/to/test.test.ts
```

### GREEN — Minimal implementation

```typescript
async function retryOperation<T>(fn: () => Promise<T>): Promise<T> {
  for (let i = 0; i < 3; i++) {
    try {
      return await fn();
    } catch (e) {
      if (i === 2) throw e;
    }
  }
  throw new Error('unreachable');
}
```

### Verify GREEN

```bash
npm test -- --testPathPattern=path/to/test.test.ts
```

### Verify all tests

```bash
npm test
```

## Anti-Pattern Examples

### Testing mock behavior

```typescript
// BAD: Testing that the mock was called, not that behavior is correct
test('creates order', () => {
  const mockRepo = { save: jest.fn() };
  const service = new OrderService(mockRepo);

  service.createOrder(order);

  expect(mockRepo.save).toHaveBeenCalledWith(order); // Tests mock, not behavior
});
```

```typescript
// GOOD: Test real behavior through the interface
test('creates order and persists it', async () => {
  const repo = new InMemoryOrderRepo();
  const service = new OrderService(repo);

  await service.createOrder(order);

  const saved = await repo.findById(order.id);
  expect(saved?.name).toBe(order.name); // Tests real outcome
});
```

### Test-only methods in production

```typescript
// BAD: destroy() only used in tests
class ConnectionPool {
  destroy() { // Test-only — dangerous in production
    this.connections.forEach(c => c.close());
    this.connections = [];
  }
}

// In tests
afterEach(() => pool.destroy());
```

```typescript
// GOOD: Test helper handles cleanup
// In test-utils/pool.ts
export function cleanupPool(pool: ConnectionPool) {
  // Use the public API or direct cleanup
  // ConnectionPool has no destroy() in production
}

// In tests
afterEach(() => cleanupPool(pool));
```

### Mocking without understanding dependencies

```typescript
// BAD: Mock breaks behavior the test depends on
test('detects duplicate server', async () => {
  // ConfigWriter mock swallows the side effect test needs!
  const mockWriter = { write: jest.fn().mockResolvedValue(undefined) };
  const svc = new ServerService(mockWriter);

  await svc.addServer(config);       // Config not actually written
  await svc.addServer(config);       // Duplicate not detected
  await expect(svc.addServer(config)).rejects.toThrow(); // FAILS
});
```

```typescript
// GOOD: Mock at the right level — preserve behavior test needs
test('detects duplicate server', async () => {
  const writer = new InMemoryConfigWriter(); // Preserves write behavior
  const svc = new ServerService(writer);

  await svc.addServer(config);
  await expect(svc.addServer(config)).rejects.toThrow('duplicate server');
});
```

### Incomplete test doubles

```typescript
// BAD: Partial object — only fields you think you need
const mockResponse = {
  status: 'success',
  data: { userId: '123', name: 'Alice' },
  // Missing: metadata that downstream code uses
};
```

```typescript
// GOOD: Mirror real response completely
const mockResponse = {
  status: 'success',
  data: { userId: '123', name: 'Alice' },
  metadata: { requestId: 'req-789', timestamp: 1234567890 },
};
```
