# TDD Examples — Go

## TDD Cycle Example

### RED — Failing test

```go
func TestRetryOperation_RetriesThreeTimes(t *testing.T) {
	attempts := 0
	operation := func() (string, error) {
		attempts++
		if attempts < 3 {
			return "", errors.New("fail")
		}
		return "success", nil
	}

	result, err := RetryOperation(operation)

	assert.NoError(t, err)
	assert.Equal(t, "success", result)
	assert.Equal(t, 3, attempts)
}
```

### Verify RED

```bash
go test ./path/to/package/... -run TestRetryOperation
```

### GREEN — Minimal implementation

```go
func RetryOperation[T any](fn func() (T, error)) (T, error) {
	var zero T
	for i := 0; i < 3; i++ {
		result, err := fn()
		if err == nil {
			return result, nil
		}
		if i == 2 {
			return zero, err
		}
	}
	return zero, errors.New("unreachable")
}
```

### Verify GREEN

```bash
go test ./path/to/package/...
```

### Verify all tests

```bash
go test ./...
```

## Anti-Pattern Examples

### Testing mock behavior

```go
// BAD: Testing that the mock was called, not that behavior is correct
func TestCreateOrder(t *testing.T) {
	mockRepo := &MockOrderRepo{}
	service := NewOrderService(mockRepo)

	service.CreateOrder(order)

	assert.True(t, mockRepo.SaveCalled) // Tests mock, not behavior
}
```

```go
// GOOD: Test real behavior through the interface
func TestCreateOrder_PersistsOrder(t *testing.T) {
	repo := NewInMemoryOrderRepo()
	service := NewOrderService(repo)

	service.CreateOrder(order)

	saved, err := repo.FindByID(order.ID)
	assert.NoError(t, err)
	assert.Equal(t, order.Name, saved.Name) // Tests real outcome
}
```

### Test-only methods in production

```go
// BAD: Reset() only used in tests
type ConnectionPool struct {
	connections []*Connection
}

func (p *ConnectionPool) Reset() { // Test-only — dangerous in production
	for _, c := range p.connections {
		c.Close()
	}
	p.connections = nil
}
```

```go
// GOOD: Test helper handles cleanup
// In testutil/pool.go
func CleanupPool(t *testing.T, pool *ConnectionPool) {
	t.Helper()
	// Use the public API or direct DB cleanup
	// ConnectionPool has no Reset() in production
}
```

### Mocking without understanding dependencies

```go
// BAD: Mock breaks behavior the test depends on
func TestAddServer_DetectsDuplicate(t *testing.T) {
	mockWriter := &MockConfigWriter{WriteFunc: func(c Config) error { return nil }}
	svc := NewServerService(mockWriter)

	svc.AddServer(config)        // Config not actually written
	err := svc.AddServer(config) // Duplicate not detected
	assert.Error(t, err)         // FAILS — mock hid the state
}
```

```go
// GOOD: Mock at the right level — preserve behavior test needs
func TestAddServer_DetectsDuplicate(t *testing.T) {
	writer := NewInMemoryConfigWriter() // Preserves write behavior
	svc := NewServerService(writer)

	svc.AddServer(config)
	err := svc.AddServer(config)
	assert.ErrorIs(t, err, ErrDuplicateServer)
}
```

### Incomplete test doubles

```go
// BAD: Partial struct — only fields you think you need
resp := &APIResponse{
	Status: "success",
	Data:   UserData{ID: "123", Name: "Alice"},
	// Missing: Metadata that downstream code uses
}
```

```go
// GOOD: Mirror real response completely
resp := &APIResponse{
	Status:   "success",
	Data:     UserData{ID: "123", Name: "Alice"},
	Metadata: ResponseMeta{RequestID: "req-789", Timestamp: time.Now()},
}
```
