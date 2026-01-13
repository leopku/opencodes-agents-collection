# AGENTS.md - Agent Guidelines for goffi

This file provides essential information for agentic coding assistants working on the goffi codebase.

## Build / Lint / Test Commands

### Formatting
```bash
go fmt ./...
gofmt -l .  # Check formatting
```

### Building
```bash
go build ./...
go build ./ffi ./types ./internal/...
```

### Testing
```bash
# Run all tests
go test ./...

# Run single test (use with -v for verbose output)
go test -v -run TestName ./ffi

# Run tests with coverage
go test -cover ./ffi ./types

# Run benchmarks (FFI performance critical!)
go test -bench=. -benchmem ./ffi
go test -bench=BenchmarkGoffiOverhead -benchmem -run=^$ ./ffi

# Platform-specific tests
GOOS=linux GOARCH=amd64 go test ./...
GOOS=windows GOARCH=amd64 go test ./...
```

### Linting
```bash
# Run golangci-lint (primary linter)
golangci-lint run --config=.golangci.yml ./...

# Run go vet on public packages only
go vet ./ffi ./types ./internal/...
```

### Quality Checks
```bash
# Comprehensive pre-release validation
bash scripts/pre-release-check.sh

# Verify dependencies
go mod verify
go mod tidy
```

## Code Style Guidelines

### Import Style
- Standard library imports first, then third-party
- No blank lines between import groups
- Use canonical import paths (github.com/go-webgpu/goffi/...)

### Naming Conventions
- **Public types/functions**: `PascalCase` (e.g., `CallFunction`, `TypeDescriptor`)
- **Private types/functions**: `camelCase` (e.g., `loadLibrary`, `prepareArgs`)
- **Constants**: `PascalCase` with context (e.g., `DefaultCall`, `WindowsCallingConvention`)
- **Test functions**: `Test*` prefix
- **Benchmark functions**: `Benchmark*` prefix
- **Package names**: lowercase, single word (e.g., `ffi`, `types`)

### Formatting
- Use `gofmt` for all Go code
- Standard Go layout: imports, constants, types, functions
- Use tabs for indentation (Go standard)

### Types
- Use `unsafe.Pointer` for FFI operations (fundamental to this library)
- Type descriptors in `types` package for FFI type definitions
- Platform-specific types use build tags (`//go:build amd64`, `//go:build linux`)

### Error Handling
- Use typed error structs (defined in `ffi/errors.go`):
  - `InvalidCallInterfaceError`, `LibraryError`, `CallingConventionError`
  - `TypeValidationError`, `UnsupportedPlatformError`
- Always check and handle errors
- Use `errors.As()` for type checking
- Never ignore errors
- Validate inputs (type safety is critical for FFI)

### Testing
- Use standard `testing` package
- Test both success and error cases
- Use table-driven tests when appropriate
- Platform-specific tests use `runtime.GOOS` checks with `t.Skip()`

### Performance Considerations
- **FFI overhead matters**: Target < 200ns (current: 88-114ns)
- Every nanosecond counts - optimize hot paths
- Reuse `CallInterface` objects where possible
- Avoid allocations in FFI call paths
- Benchmark before/after changes with `benchstat`

### Platform-Specific Code
- Use build tags: `//go:build linux`, `//go:build windows`, `//go:build amd64`, `//go:build arm64`
- Assembly files in `internal/arch/*/` use platform-specific ABIs
- Document platform limitations clearly

### Comments
- Add godoc comments for exported functions/types
- Comments for complex logic (especially assembly)
- Self-documenting code preferred

### Git Workflow
- Follow Git-Flow branching model
- Commit message format: `<type>(<scope>): <description>`
- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `experiment`

## Architecture Notes

- **ffi/**: Core FFI package (public API)
- **types/**: Type descriptors and calling conventions
- **internal/arch/**: Architecture-specific implementations (amd64, arm64)
- **internal/dl/**: Dynamic library loading
- **internal/fakecgo/**: runtime.cgocall integration
- **internal/syscall/**: Low-level system calls

## Project-Specific Notes

- This is a **zero-CGO FFI library** - CGO_ENABLED=0 is intentional
- Race detector is not supported (zero-CGO limitation)
- Assembly code is critical and must be carefully tested
- Platform support: Linux, Windows, macOS (AMD64 + ARM64)
- Current coverage: 89.1% (maintain >70%)
- Go version: 1.25+

## Before Committing

1. Format code: `go fmt ./...`
2. Run linter: `golangci-lint run --config=.golangci.yml ./...`
3. Run tests: `go test ./...`
4. Run benchmarks: `go test -bench=. -benchmem ./ffi`
5. Verify FFI overhead < 200ns
6. Check coverage: `go test -cover ./ffi ./types`
