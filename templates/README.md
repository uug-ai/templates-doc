# README Template

> This document is a **template and style guide** for writing high-quality README files across uug-ai repositories. Copy the structure below, replace the placeholder values (wrapped in `{{ }}`), and remove any sections that don't apply to your project.

---

## Template starts here

---

<!-- Badges: adjust URLs to match your repo. Common badges include Go version, license, docs, code quality, coverage, and latest release. -->

```markdown
[![Go Version](https://img.shields.io/badge/Go-{{ GO_VERSION }}-blue.svg)](https://go.dev/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![GoDoc](https://godoc.org/github.com/uug-ai/{{ REPO_NAME }}?status.svg)](https://godoc.org/github.com/uug-ai/{{ REPO_NAME }})
[![Go Report Card](https://goreportcard.com/badge/github.com/uug-ai/{{ REPO_NAME }})](https://goreportcard.com/report/github.com/uug-ai/{{ REPO_NAME }})
[![codecov](https://codecov.io/gh/uug-ai/{{ REPO_NAME }}/graph/badge.svg?token={{ CODECOV_TOKEN }})](https://codecov.io/gh/uug-ai/{{ REPO_NAME }})
[![Release](https://img.shields.io/github/release/uug-ai/{{ REPO_NAME }}.svg)](https://github.com/uug-ai/{{ REPO_NAME }}/releases/latest)
```

> **Tip:** Only include badges that are relevant and actively maintained. Broken badge links look worse than no badges at all.

---

### Title & Description

```markdown
# {{ Project Name }}

{{ A one- or two-sentence description of what the project does and why it exists. Keep it concise and focused on the value it provides. }}
```

**Good examples:**

- *"Universal MongoDB database driver for Go with built-in observability and functional options pattern."*
- *"Universal message queue client for Go with RabbitMQ support and built-in validation using the functional options builder pattern."*
- *"A Go library that provides a simple and flexible interface for distributed tracing using OpenTelemetry."*

**Bad examples:**

- *"This is a project."*
- *"Some code I wrote."*

---

### Features

List features as a bulleted list. Use **bold** for the feature name and a short explanation after it.

```markdown
## Features

- **{{ Feature Name }}**: {{ Short description of the feature }}
- **{{ Feature Name }}**: {{ Short description of the feature }}
- **{{ Feature Name }}**: {{ Short description of the feature }}
- **{{ Feature Name }}**: {{ Short description of the feature }}
- **{{ Feature Name }}**: {{ Short description of the feature }}
```

**Good example (from [database](https://github.com/uug-ai/database)):**

```markdown
## Features

- **MongoDB Support**: Full MongoDB driver integration with connection pooling
- **Options Builder Pattern**: Clean, fluent interface for configuration
- **Built-in Validation**: Compile-time type safety with validation
- **OpenTelemetry Integration**: Distributed tracing and observability out of the box
- **Context Support**: Full context.Context support for timeouts and cancellation
- **Comprehensive Tests**: Full test coverage including mocks
- **Production Ready**: Optimized for high-performance applications
```

> **Tip:** Aim for 5–8 features. Too many water down the impact; too few make the project look incomplete.

---

### Installation

```markdown
## Installation

\```bash
go get github.com/uug-ai/{{ REPO_NAME }}
\```
```

> If your project supports additional installation methods (Docker, binary downloads), add them as sub-sections.

---

### Environment

Describe the prerequisites, setup steps, and — most importantly — the environment variables that configure the application. Scan your project for all `os.Getenv` calls (or your framework's equivalent) and list every variable in the table below.

```markdown
## Environment

### Prerequisites

- **Go** {{ GO_VERSION }} or later
- **Docker** (optional, for containerized development)
- **Make** (optional, for task automation)

### Setup

\```bash
# Clone the repository
git clone https://github.com/uug-ai/{{ REPO_NAME }}.git
cd {{ REPO_NAME }}

# Install dependencies
go mod download

# Verify the setup
go build ./...
go test ./...
\```

### Environment Variables

Next to volume mounts or configuration files, you can override the configuration using environment variables. This makes deploying with `kubernetes` much easier and more scalable.

| Variable | Description | Default |
|----------|-------------|---------|
| `{{ ENV_VAR_1 }}` | {{ Short explanation of what this variable controls. }} | `"{{ default }}"` |
| `{{ ENV_VAR_2 }}` | {{ Short explanation of what this variable controls. }} | `"{{ default }}"` |
| `{{ ENV_VAR_3 }}` | {{ Short explanation of what this variable controls. }} | `""` |
| … | … | … |

> **How to build this table:** search your codebase for `os.Getenv`, `viper.Get*`, or any config-loading calls. Each hit should become a row. Keep the descriptions short (one sentence) and always provide the default — use `""` when none is set.

**Example `.env` file:**

\```env
{{ ENV_VAR_1 }}=value1
{{ ENV_VAR_2 }}=value2
{{ ENV_VAR_3 }}=value3
\```

> **Tip:** Never commit `.env` files with real credentials. Add `.env` to your `.gitignore`.
```

> **Tip:** Only include prerequisites that are actually required. Mark optional tools clearly so users aren't blocked unnecessarily. For the environment variables table, aim to be **exhaustive** — list every variable the application reads, even optional ones. Users should never have to dig through source code to find a config knob.

---

### Quick Start

Provide the **shortest possible** working example that shows the core value of the library. The reader should be able to copy-paste this and have something running.

```markdown
## Quick Start

\```go
package main

import (
    "context"
    "log"
    "github.com/uug-ai/{{ REPO_NAME }}/pkg/{{ PACKAGE }}"
)

func main() {
    // 1. Build options
    opts := {{ PACKAGE }}.New{{ Type }}Options().
        Set{{ Option1 }}("value1").
        Set{{ Option2 }}("value2").
        Build()

    // 2. Create client
    client, err := {{ PACKAGE }}.New(opts)
    if err != nil {
        log.Fatal(err)
    }

    // 3. Use the client
    ctx := context.Background()
    // ... minimal usage example ...

    log.Println("Success!")
}
\```
```

> **Tip:** The Quick Start should be **under 30 lines** of code. Save detailed usage for the Usage Examples section.

---

### Core Concepts

Explain the design patterns and architectural decisions that users need to understand.

```markdown
## Core Concepts

### {{ Pattern Name (e.g. Options Builder Pattern) }}

All components use the options builder pattern. This provides:

- **Clean Syntax**: Build options separately, then pass to constructor
- **Readability**: Self-documenting method chains
- **Separation of Concerns**: Options building is separate from client creation
- **Validation**: Built-in validation when creating the client
- **Type Safety**: Compile-time type checking
- **Flexibility**: Configure only what you need

### Creating a {{ Client Type }}

Each connection follows this pattern:

1. Build Options using `{{ package }}.New{{ Type }}Options()` with method chaining
2. Call `.Build()` to get the options object
3. Create Client by passing options to `{{ package }}.New(opts)`
4. Use the client for operations
```

---

### Usage Examples

Provide real-world examples with detailed code blocks. Group related operations under sub-headings.

```markdown
## Usage Examples

### {{ Use Case Title (e.g. "MongoDB Connection", "Creating Spans") }}

{{ Brief description of the scenario. }}

\```go
// Full working code example
\```

### {{ Another Use Case }}

{{ Brief description. }}

\```go
// Full working code example
\```
```

**Guidelines:**

- Each example should be a **complete, runnable** code block (include imports)
- Add inline comments to explain what each section does
- Show both the **happy path** and **error handling**
- If your library has a fluent API, show the method chain clearly

---

### Project Structure

Show the directory tree so contributors can orient themselves quickly.

```markdown
## Project Structure

\```
.
├── pkg/
│   └── {{ package }}/            # Core implementation
│       ├── {{ main_file }}.go    # Main struct and logic
│       ├── {{ impl_file }}.go    # Implementation details
│       ├── {{ test_file }}.go    # Tests
│       ├── option.go             # Functional option types
│       ├── mock.go               # Mock implementations
│       └── mock_test.go          # Mock tests
├── main.go
├── go.mod
├── go.sum
├── Dockerfile
└── README.md
\```
```

> **Tip:** Keep it shallow—show the top 2-3 levels. Add a short comment after each entry explaining its purpose.

---

### Configuration

#### Options Builder Pattern (Recommended)

```markdown
## Configuration

### Using the Options Builder Pattern (Recommended)

\```go
opts := {{ package }}.New{{ Type }}Options().
    Set{{ Option1 }}("value1").
    Set{{ Option2 }}("value2").
    Set{{ Option3 }}(10).
    Build()

client, err := {{ package }}.New(opts)
\```
```

#### Environment Variables

```markdown
### Environment Variables

You can load configuration from environment variables:

\```go
import "os"

opts := {{ package }}.New{{ Type }}Options().
    Set{{ Option1 }}(os.Getenv("{{ ENV_VAR_1 }}")).
    Set{{ Option2 }}(os.Getenv("{{ ENV_VAR_2 }}")).
    Build()

client, err := {{ package }}.New(opts)
\```

**Example `.env` file:**

\```env
{{ ENV_VAR_1 }}=value1
{{ ENV_VAR_2 }}=value2
\```
```

---

### Validation

```markdown
## Validation

{{ Package }} options use [go-playground/validator](https://github.com/go-playground/validator) for configuration validation. All required fields must be provided:

- `{{ Field1 }}` - {{ Description }} (required)
- `{{ Field2 }}` - {{ Description }} (required)
- `{{ Field3 }}` - {{ Description }} (optional)

Validation is automatically performed when calling `{{ package }}.New(opts)`, ensuring invalid configurations are caught before the client is created.
```

---

### Error Handling

```markdown
## Error Handling

The options builder pattern provides clear error handling:

\```go
// Build options (no validation here)
opts := {{ package }}.New{{ Type }}Options().
    Set{{ Option1 }}("value").
    // Missing required fields...
    Build()

// Validation happens when creating the client
client, err := {{ package }}.New(opts)
if err != nil {
    // Validation error caught at client creation time
    log.Printf("Configuration error: %v", err)
    return
}

// Runtime errors during operations
err = client.DoSomething(ctx)
if err != nil {
    log.Printf("Operation error: %v", err)
    return
}
\```
```

---

### Testing

```markdown
## Testing

Run the test suite:

\```bash
go test ./...
\```

Run tests with coverage:

\```bash
go test -cover ./...
\```

Run tests for specific components:

\```bash
# All package tests
go test ./pkg/{{ package }} -v

# Specific test
go test ./pkg/{{ package }} -run Test{{ Name }} -v
\```
```

> If your library provides mock implementations for testing, document them with full examples (see the [database](https://github.com/uug-ai/database) README for a reference on how to document mocks).

---

### Contributing

```markdown
## Contributing

Contributions are welcome! When adding new features, please follow the patterns demonstrated in this repository.

### Development Guidelines

1. Fork the repository
2. Create a feature branch (`git checkout -b feat/amazing-feature`)
3. Follow the existing code patterns
4. Add comprehensive tests for your changes
5. Ensure all tests pass: `go test ./...`
6. Commit your changes following [Conventional Commits](https://www.conventionalcommits.org/)
7. Push to your branch (`git push origin feat/amazing-feature`)
8. Open a Pull Request

### Commit Message Format

\```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
\```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `types`

**Scopes:** (adapt to your project)

- `{{ scope1 }}` - {{ Description }}
- `{{ scope2 }}` - {{ Description }}
- `docs` - Documentation updates
- `tests` - Test updates

**Examples:**

\```
feat({{ scope }}): add connection pooling support
fix({{ scope }}): correct timeout handling
docs(readme): update configuration examples
\```
```

---

### License

```markdown
## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
```

---

### Dependencies

```markdown
## Dependencies

This project uses the following key libraries:

- [{{ dependency_name }}]({{ dependency_url }}) - {{ Short description }}
- [{{ dependency_name }}]({{ dependency_url }}) - {{ Short description }}
- [go-playground/validator](https://github.com/go-playground/validator) - Struct validation

See [go.mod](go.mod) for the complete list of dependencies.
```

---

### Support

```markdown
## Support

- **Issues**: [GitHub Issues](https://github.com/uug-ai/{{ REPO_NAME }}/issues)
- **Discussions**: [GitHub Discussions](https://github.com/uug-ai/{{ REPO_NAME }}/discussions)
- **Documentation**: See inline code comments and examples above
```

---

## Section Checklist

Use this checklist to verify your README is complete:

- [ ] **Badges** — Go version, license, docs, report card, coverage, release
- [ ] **Title & description** — Clear, one-sentence project summary
- [ ] **Features** — 5–8 bold-labeled bullet points
- [ ] **Installation** — `go get` command
- [ ] **Environment Variables** — Exhaustive table of all env vars with descriptions and defaults
- [ ] **Quick Start** — Minimal working example (< 30 lines)
- [ ] **Core Concepts** — Design patterns and architecture
- [ ] **Usage Examples** — Detailed, runnable code for common scenarios
- [ ] **Project Structure** — Directory tree with comments
- [ ] **Configuration** — Builder pattern + environment variables + `.env` example
- [ ] **Validation** — Required fields and validation behavior
- [ ] **Error Handling** — Clear example of validation vs. runtime errors
- [ ] **Testing** — Commands to run tests and coverage
- [ ] **Contributing** — Dev guidelines + conventional commit format
- [ ] **License** — MIT with link to LICENSE file
- [ ] **Dependencies** — Key libraries with links
- [ ] **Support** — Links to issues and discussions

## Writing Tips

1. **Lead with value** — The first sentence should answer *"What does this do and why should I care?"*
2. **Show, don't tell** — Prefer code examples over prose descriptions.
3. **Keep it scannable** — Use headings, bullet points, and code blocks liberally. Walls of text get skipped.
4. **Copy-paste ready** — Every code example should work if pasted into a Go file with the right imports.
5. **Consistent formatting** — Use the same bullet style (`-` not `*` or `•`), the same heading hierarchy, and the same code fence language tags throughout.
6. **Update when you ship** — A README that doesn't match the code is worse than no README. Update it as part of every PR that changes the public API.
