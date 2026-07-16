---
name: golang-cli-programs
license: MIT
description: How to structure code within a Golang CLI application using spf13/cobra and charmbracelet/fang. Use this when creating CLI programs or adding commands.
---

# Golang CLI Program Architecture

When building Golang CLI applications, follow these guidelines using [cobra][cobra] and [fang][fang].

[cobra]: https://github.com/spf13/cobra
[fang]: https://github.com/charmbracelet/fang

## Folder and File Structure

```
cmd
├── root.go              # Root command, shared flags
└── [entity]             # One folder per resource/entity
    ├── create.go
    ├── list.go
    └── delete.go
internal
├── operations/          # Core business logic (no cobra, no ui imports)
│   ├── [entity]
│   │   ├── create.go
│   │   ├── list.go
│   │   └── delete.go
│   └── errors.go        # Domain-specific errors
main.go                  # Entry point, only calls fang.Execute()
```

## Dependency Rules

- `cmd` can call `operations`
- `operations` can call other `operations`
- `main.go` can only call `cmd`
- Nothing in `internal/` imports cobra, fang, or ui packages

## Layers

### main.go

Application entry point. Minimal: wire up root command and call `fang.Execute()`.

```go
package main

import (
    "context"
    "log"

    "github.com/your/app/cmd"
    "github.com/charmbracelet/fang"
)

func main() {
    root := cmd.Root()
    root.AddCommand(
        entity.CreateCmd(),
        entity.ListCmd(),
        entity.DeleteCmd(),
    )

    if err := fang.Execute(context.Background(), root); err != nil {
        log.Fatal(err)
    }
}
```

### cmd/root.go

Root command definition. Define shared flags here (verbose, output format, etc.).

```go
package cmd

import "github.com/spf13/cobra"

var verbose bool

func Root() *cobra.Command {
    cmd := &cobra.Command{
        Use:   "app",
        Short: "Your CLI application",
    }

    cmd.PersistentFlags().BoolVarP(&verbose, "verbose", "v", false, "verbose output")

    return cmd
}
```

### cmd/[entity]/[action].go

Thin wrappers around operations. Parse flags, call operation, return result. No business logic.

```go
package entity

import (
    "github.com/spf13/cobra"
    "github.com/your/app/internal/operations"
)

func CreateCmd() *cobra.Command {
    var (
        name   string
        dryRun bool
    )

    cmd := &cobra.Command{
        Use:     "create [flags] <target>",
        Short:   "Create a new entity",
        Example: `  app create myresource --name "My Name"
  app create myresource --dry-run`,
        Args: cobra.ExactArgs(1),
        RunE: func(cmd *cobra.Command, args []string) error {
            result, err := operations.Create(cmd.Context(), operations.CreateInput{
                Name:   name,
                Target: args[0],
                DryRun: dryRun,
            })
            if err != nil {
                return err // Fang handles error formatting
            }

            cmd.Println("Created:", result.Name)
            return nil
        },
    }

    cmd.Flags().StringVarP(&name, "name", "n", "", "entity name")
    _ = cmd.MarkFlagRequired("name")
    cmd.Flags().BoolVar(&dryRun, "dry-run", false, "preview without creating")

    return cmd
}
```

### internal/operations/[entity]/[action].go

Pure business logic. No CLI concerns, no cobra imports, no `fmt.Print`, no `os.Exit`. Return results and errors.

```go
package operations

import (
    "context"
    "errors"
)

type CreateInput struct {
    Name   string
    Target string
    DryRun bool
}

type CreateResult struct {
    Name string
}

func Create(ctx context.Context, input CreateInput) (*CreateResult, error) {
    if input.Name == "" {
        return nil, errors.New("name is required")
    }

    if input.DryRun {
        return &CreateResult{Name: "would create: " + input.Name}, nil
    }

    // Actual work here...
    return &CreateResult{Name: input.Name}, nil
}
```

### internal/operations/errors.go

Domain-specific errors for consistent error handling.

```go
package operations

import "errors"

var (
    ErrNotFound     = errors.New("not found")
    ErrAlreadyExists = errors.New("already exists")
    ErrUnauthorized = errors.New("unauthorized")
)
```



## Fang Features

`fang.Execute()` automatically provides:

- Styled help and usage pages
- Styled errors (already handled, commands just return errors)
- `--version` / `-v` flag (set via `WithVersion`)
- Hidden `man` command for manpage generation
- Hidden `completion` command for shell completions

Commands output via `cmd.Println()`. For custom styled output, use lipgloss directly in commands.

### Fang Options

```go
fang.Execute(ctx, root,
    fang.WithVersion("1.0.0"),
    fang.WithCommit("abc123"),
    fang.WithoutManpage(),
    fang.WithoutCompletions(),
    fang.WithNotifySignal(os.Interrupt),
)
```

## Command Grouping

Organize related commands with groups for better help output:

```go
root.AddGroup(&cobra.Group{
    ID:    "entities",
    Title: "Entity Commands:",
})

create := &cobra.Command{Use: "create", GroupID: "entities", ...}
root.AddCommand(create)
```

## Adding a New Command

1. **Create operation** in `internal/operations/[entity]/[action].go`
2. **Create command** in `cmd/[entity]/[action].go` as thin wrapper
3. **Register** in `main.go`
4. **Add examples** to command's `Example` field
