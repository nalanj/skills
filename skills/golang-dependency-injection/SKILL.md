---
name: golang-dependency-injection
license: MIT
description: Guidance for implementing dependency injection in Go. Use when setting up structs with injectable dependencies, creating operation types, or writing tests that need to mock dependencies.
---

# Dependency Injection in Go

Dependency injection in Go should be implemented using structs with function fields, often called "operations" structs.

## Struct Pattern

Define your operation struct with function fields for its dependencies:

```go
type UserOperations struct {
    GetUser    func(ctx context.Context, id string) (*User, error)
    CreateUser func(ctx context.Context, user *User) error
    DeleteUser func(ctx context.Context, id string) error
    // ...
}
```

## Constructor with Defaults

Create a constructor function that sets the default implementations:

```go
func NewUserOperations(db *sql.DB) *UserOperations {
    return &UserOperations{
        GetUser: func(ctx context.Context, id string) (*User, error) {
            // actual implementation using db
            row := db.QueryRowContext(ctx, "SELECT * FROM users WHERE id = $1", id)
            // ...
        },
        CreateUser: func(ctx context.Context, user *User) error {
            // actual implementation using db
            // ...
        },
        DeleteUser: func(ctx context.Context, id string) error {
            // actual implementation using db
            // ...
        },
    }
}
```

## Testing with Dependency Injection

In tests, create a new struct instance and replace the functions you need to mock:

```go
func TestCreateUser_Success(t *testing.T) {
    ops := &UserOperations{
        GetUser: func(ctx context.Context, id string) (*User, error) {
            return nil, nil // not called in this test
        },
        CreateUser: func(ctx context.Context, user *User) error {
            // mock implementation
            return nil
        },
        DeleteUser: func(ctx context.Context, id string) error {
            return nil // not called in this test
        },
    }

    // test using ops
}
```

## When to Test Services Directly

**Do NOT mock service-level functions** (like database queries) when testing code that uses them. Instead, test the service layer itself against a real database (often using transactions that rollback).

Functions that directly interact with external services (databases, HTTP clients, etc.) should be tested by:
1. Testing the actual implementation against a test database
2. Using transactions that rollback after each test
3. Or using a dedicated test database instance

Mock these interactions only at the boundaries where they are defined (i.e., in integration tests or when testing higher-level orchestration code).
